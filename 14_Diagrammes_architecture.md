# 14 — Diagrammes d'architecture

## Architecture globale de l'application

```
┌─────────────────────────────────────────────────────────────────┐
│                        TAURI 2 (shell)                          │
│                                                                 │
│  ┌─────────────────────────┐    ┌───────────────────────────┐  │
│  │   FRONTEND (WebView)    │    │     BACKEND (Rust)        │  │
│  │                         │    │                           │  │
│  │  React 18 + TypeScript  │    │  calculator/              │  │
│  │  Zustand (stores)       │◄──►│    budget.rs              │  │
│  │  TailwindCSS            │    │    housing.rs             │  │
│  │  Recharts               │    │    purchase.rs            │  │
│  │  Framer Motion          │    │    aids.rs                │  │
│  │                         │    │    scoring.rs             │  │
│  │  invoke() →             │    │    projection.rs          │  │
│  │  ← Result<T, String>    │    │    rules.rs               │  │
│  │                         │    │                           │  │
│  └─────────────────────────┘    │  SQLite (rusqlite)        │  │
│                                  │  Serde JSON               │  │
│                                  └───────────┬───────────────┘  │
│                                              │                   │
│                                   ┌──────────▼────────────┐     │
│                                   │   SQLite DB           │     │
│                                   │   $APPDATA/simubudget │     │
│                                   │   /data.db            │     │
│                                   └───────────────────────┘     │
└─────────────────────────────────────────────────────────────────┘
              │ HTTPS uniquement
              ▼
     ┌─────────────────┐
     │  Claude API     │
     │  Anthropic      │  (assistant conversationnel — optionnel)
     └─────────────────┘
```

---

## Flux de données — Cas général

```
Utilisateur
    │
    │  (saisie, clic, déplacement slider)
    ▼
Interface React
    │
    │  (appel d'action de store)
    ▼
Hooks / Actions Zustand
    │
    │  (mise à jour optimiste du store)
    ▼
Store Zustand ──────────────────────────────────┐
    │                                            │
    │  invoke("calculate_budget", { profile })   │ (si calcul financier)
    ▼                                            │
Tauri Command Handler (Rust)                    │
    │                                            │
    │  calculator::budget::compute(&profile)     │
    ▼                                            │
Résultat : SimulationResult JSON               │
    │                                            │
    └───────────────────────────────────────────►│
                                                 │
                                        Store Zustand (résultat)
                                                 │
                                                 ▼
                                        Re-render React
                                        (composants abonnés)
```

---

## Flux de données — Ajout d'une dépense

```
Utilisateur saisit : "Lidl — 78 € — Alimentation"
    │
    ▼
<ExpenseForm /> → useExpenses().addExpense(...)
    │
    ▼
expenseStore.addExpense({
  category: 'alimentation',
  realAmount: 7800,    ← en centimes
  type: 'real',
  date: new Date()
})
    │
    ▼
getEnvelopeStatus('alimentation') recalculé
    │
    ├── planned: 40000 (= 400 €)
    ├── real:    33200 (= 332 €)   ← 140 + 192... + 78 nouveau
    ├── remaining: 6800 (= 68 €)
    └── ratio: 0.83 → état ORANGE (entre 70 % et 100 %)
    │
    ▼
<EnvelopeCard /> re-render → "Alimentation — 68 € restants 🟠"
    │
    ▼
Si ratio > 1.0 → <AlertList /> re-render avec alerte VIGILANCE
```

---

## Flux de mise à jour automatique

```
Application lancée
    │
    ▼
tauri-plugin-updater : check_update()
    │
    ├── Requête HTTPS → latest.json (GitHub Releases)
    │
    ├── Version distante > version locale ?
    │       │
    │       OUI → Dialog "Mise à jour disponible — v1.x.x"
    │             │
    │             └── Utilisateur accepte
    │                     │
    │                     ▼
    │               Téléchargement binaire
    │                     │
    │                     ▼
    │               Vérification signature .sig
    │               (avec clé publique intégrée)
    │                     │
    │                     ├── Signature valide → Installation
    │                     └── Signature invalide → Annulation + alerte
    │
    └── Version identique → Aucune action, démarrage normal
```

---

## Flux de simulation achat — Slider durée

```
Slider "Durée : 20 ans" → glisse vers → "23 ans"
    │
    │  (événement onChange en continu)
    ▼
useDebounce(23, 150ms)  ← attente 150 ms après arrêt
    │
    ▼
purchaseStore.setDuration(23)
    │
    ▼
invoke("simulate_purchase", { input: { ...purchaseInput, loanDurationYears: 23 } })
    │
    ▼
[Rust] calculator::purchase::compute(&input)
    ├── monthly_payment(157_000.0, 3.5, 276)  → 825.40 €
    ├── notary_fees(160_000.0, false, "69")   → 12_000 €
    ├── calculate_ptz("Lyon", 1, 26_000.0)    → 40_000 €
    ├── debt_ratio(825.40 + assurance, 2400)  → 36.8% → 33.1%
    └── disposable_income(2400, 825.40, ...)  → 1_140 €
    │
    ▼
PurchaseResult { monthly: 825, debt_ratio: 0.331, ... }
    │
    ▼
Re-render simultané de :
    ├── <DebtGauge />         : 38.0% 🔴 → 33.1% 🟢
    ├── <LoanSummary />       : 1 010 €/mois → 825 €/mois
    ├── <TotalCostDisplay />  : mis à jour
    └── <PurchaseAlerts />    : alerte HCSF disparaît
```

---

## Architecture des modules Rust

```
calculator/ (logique métier PURE — pas de Tauri)
    │
    ├── budget.rs          Reste à vivre réel
    │     └── compute(&UserProfile) → BudgetResult
    │
    ├── housing.rs         Location
    │     ├── estimate_apl(loyer, zone, revenus, famille) → f64
    │     ├── effort_rate(loyer_cc, revenus) → f64
    │     └── max_affordable_rent(revenus, aides) → f64
    │
    ├── purchase.rs        Achat immobilier
    │     ├── monthly_payment(capital, rate, months) → f64
    │     ├── notary_fees(price, is_new, dept) → f64
    │     ├── calculate_ptz(price, city, size, income, is_new) → Option<PtzResult>
    │     ├── debt_ratio(monthly_total, revenues) → f64
    │     └── compute(&PurchaseInput) → PurchaseResult
    │
    ├── aids.rs            Aides sociales
    │     ├── prime_activite(revenus, famille) → f64
    │     └── allocations_familiales(enfants) → f64
    │
    ├── scoring.rs         Score SSF
    │     └── compute_ssf(&BudgetResult) → SsfResult (0.0..=100.0)
    │
    ├── projection.rs      Projections temporelles
    │     └── project(profile, events, months) → Vec<MonthProjection>
    │
    └── rules.rs           Moteur d'alertes
          └── apply_all_rules(&SimulationResult) → Vec<Alert>
```
