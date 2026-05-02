# 08 — Architecture backend Tauri

## Pourquoi Rust pour les calculs

Tous les calculs financiers de SimuBudget sont implémentés en Rust, pas en JavaScript. Ce choix n'est pas arbitraire.

Les nombres flottants JavaScript peuvent produire des résultats inattendus sur des montants (`0.1 + 0.2 !== 0.3`). Pour des calculs financiers — où une erreur de quelques euros peut fausser une décision importante — on ne peut pas se permettre ce genre d'imprécision. Le Rust `f64` avec gestion explicite des erreurs est bien plus fiable.

De plus, les calculs Rust sont testables indépendamment de l'interface. On peut vérifier que `monthly_payment(200_000.0, 3.5, 240)` retourne exactement `1159.92 ±0.50 €` sans lancer l'application.

---

## Stack technique backend

| Technologie | Rôle | Version |
|---|---|---|
| Tauri 2 | Framework desktop, bridge JS↔Rust | ^2.0 |
| Rust | Calculs financiers, accès système | stable |
| rusqlite (bundled) | Base de données SQLite locale | ^0.31 |
| serde / serde_json | Sérialisation JSON (commandes Tauri) | ^1 |
| chrono | Manipulation des dates en Rust | ^0.4 |
| thiserror | Gestion d'erreurs typées | ^1 |

---

## Structure des modules Rust

```
src-tauri/src/
├── main.rs                     # Point d'entrée + enregistrement des commandes
├── lib.rs                      # Re-exports
│
├── commands/                   # Handlers Tauri — pont entre JS et Rust
│   ├── mod.rs
│   ├── budget.rs               # calculate_budget, simulate_housing
│   ├── purchase.rs             # simulate_purchase
│   ├── aids.rs                 # calculate_apl, calculate_ptz
│   ├── scoring.rs              # compute_ssf
│   ├── profile.rs              # save_profile, load_profile
│   ├── scenarios.rs            # run_scenario, save_scenario
│   └── csv.rs                  # parse_bank_csv
│
├── calculator/                 # Logique métier PURE — pas de Tauri ici
│   ├── mod.rs
│   ├── budget.rs               # Reste à vivre réel
│   ├── housing.rs              # Location : APL, taux d'effort
│   ├── purchase.rs             # Achat : crédit, PTZ, frais de notaire
│   ├── aids.rs                 # Prime d'activité, allocations familiales
│   ├── scoring.rs              # SSF et sous-scores
│   ├── projection.rs           # Projections temporelles
│   └── rules.rs                # Moteur de règles + alertes
│
├── models/                     # Structs Rust sérialisables (miroir des types TS)
│   ├── mod.rs
│   ├── profile.rs
│   ├── budget.rs
│   ├── purchase.rs
│   ├── alerts.rs
│   └── scenarios.rs
│
├── data/                       # Données de référence embarquées
│   ├── mod.rs
│   ├── apl_zones.rs            # Plafonds APL par zone et composition familiale
│   ├── ptz_data.rs             # Zones PTZ, quotités, plafonds revenus
│   ├── notary_fees.rs          # Droits de mutation par département
│   └── reference_costs.rs     # Coûts alimentation, transport, énergie
│
└── db/                         # Persistance SQLite
    ├── mod.rs
    ├── migrations.rs           # Gestion des migrations versionnées
    ├── profile_repo.rs         # CRUD profils
    └── scenario_repo.rs        # CRUD scénarios
```

---

## Commandes Tauri disponibles

Ces commandes sont appelables depuis le frontend via `invoke("nom_commande", { params })`.

| Commande | Input | Output | Description |
|---|---|---|---|
| `calculate_budget` | `UserProfile` | `SimulationResult` | Calcul complet budget + SSF + alertes |
| `simulate_housing` | `HousingInput` | `HousingResult` | Simulation location (APL, taux effort) |
| `simulate_purchase` | `PurchaseInput` | `PurchaseResult` | Simulation achat complet |
| `calculate_apl` | `AplInput` | `AplResult` | Estimation APL isolée |
| `calculate_ptz` | `PtzInput` | `PtzResult` | Calcul PTZ isolé |
| `compute_ssf` | `UserProfile` | `SsfResult` | Score SSF uniquement |
| `save_profile` | `UserProfile` | `()` | Persistance profil en SQLite |
| `load_profile` | `id: String` | `UserProfile` | Chargement profil |
| `parse_bank_csv` | `CsvInput` | `Vec<Transaction>` | Import relevé bancaire |

---

## Exemple de calcul Rust : mensualité de crédit

```rust
// calculator/purchase.rs

/// Calcule la mensualité d'un crédit immobilier
/// Formule : M = C × [t / (1 - (1+t)^-n)]
/// C = capital emprunté, t = taux mensuel (taux_annuel/12/100), n = durée en mois
pub fn monthly_payment(capital: f64, annual_rate: f64, duration_months: u32) -> f64 {
    if annual_rate == 0.0 {
        return capital / duration_months as f64;
    }
    let t = annual_rate / 12.0 / 100.0;
    let n = duration_months as f64;
    capital * (t / (1.0 - (1.0 + t).powf(-n)))
}
```

---

## Gestion des erreurs

Toutes les erreurs Rust utilisent un type unifié `SimuError`. Les commandes Tauri retournent `Result<T, String>` (la `String` est la sérialisation de l'erreur pour le JSON).

```rust
#[derive(Debug, thiserror::Error, serde::Serialize)]
pub enum SimuError {
    #[error("Données de profil invalides : {0}")]
    InvalidProfile(String),
    #[error("Calcul impossible : {0}")]
    CalculationError(String),
    #[error("Données de référence manquantes pour : {0}")]
    MissingReferenceData(String),
    #[error("Erreur base de données : {0}")]
    DatabaseError(String),
}
```

**Règles absolues :**
- Zéro `unsafe` dans le code Rust
- Toutes les erreurs gérées via `Result<T, SimuError>`
- Pas de `unwrap()` ou `expect()` en dehors des tests

---

## Base de données SQLite

Le fichier de base de données est stocké dans `$APPDATA/simubudget/data.db` (Windows) ou `~/.local/share/simubudget/data.db` (Linux/Mac). Il n'est jamais accessible depuis le réseau.

Les migrations sont versionnées et appliquées automatiquement au démarrage :

```rust
// db/migrations.rs
pub fn get_migrations() -> Migrations<'static> {
    Migrations::new(vec![
        M::up(include_str!("../migrations/001_initial.sql")),
        M::up(include_str!("../migrations/002_add_purchase.sql")),
        // Chaque nouvelle migration s'ajoute ici
    ])
}
```

---

## Permissions Tauri

```json
{
  "app": {
    "security": {
      "csp": "default-src 'self'; connect-src 'self' https://api.anthropic.com"
    }
  },
  "plugins": {
    "fs": {
      "scope": ["$APPDATA/simubudget/**", "$DOWNLOAD/**"]
    },
    "dialog": { "open": true, "save": true }
  }
}
```

L'accès réseau est limité à `api.anthropic.com` (assistant IA). Tout le reste fonctionne hors ligne.

---

## Pourquoi Tauri plutôt qu'Electron

| Critère | Tauri 2 | Electron |
|---|---|---|
| Taille du bundle | ~5-12 MB | ~120-200 MB |
| RAM au repos | ~50-80 MB | ~200-400 MB |
| Sécurité | Rust + permissions fines | Node.js sandbox large |
| Performance backend | Natif Rust | JS + Node |
| Mise à jour auto | Intégrée | Requiert electron-updater |

Pour une application financière locale qui doit être légère, sécurisée et précise dans ses calculs, Tauri est le bon choix.
