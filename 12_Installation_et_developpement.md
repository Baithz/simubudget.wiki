# 12 — Installation et développement

## Prérequis

Avant de cloner le projet, assurez-vous d'avoir installé :

| Outil | Version minimale | Installation |
|---|---|---|
| Node.js | 20+ | https://nodejs.org |
| Rust | stable | `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \| sh` |
| Tauri CLI | 2.x | `cargo install tauri-cli --version "^2.0"` |
| **Windows uniquement** | | |
| Visual Studio C++ Build Tools | 2022 | Nécessaire pour compiler Rust sur Windows |
| WebView2 Runtime | — | Pré-installé sur Windows 11, disponible sur le site Microsoft pour Windows 10 |

---

## Installation du projet

```bash
# Cloner le dépôt
git clone https://github.com/kremer-regis/simubudget.git
cd simubudget

# Installer les dépendances Node
npm install

# Vérifier que Rust compile
cd src-tauri && cargo check && cd ..

# Lancer en développement
npm run dev
```

Au premier lancement de `npm run dev`, Tauri compile le backend Rust (cela peut prendre 2-3 minutes). Les compilations suivantes sont incrémentales et beaucoup plus rapides.

---

## Commandes disponibles

```bash
# Développement avec hot reload (frontend) + recompilation Rust auto
npm run dev

# Vérification de types TypeScript (sans générer de fichiers)
npm run type-check

# Tests React (Vitest)
npm run test

# Tests en mode watch (relance à chaque modification)
npm run test:watch

# Tests Rust (cargo test)
npm run test:rust

# Tous les tests (React + Rust)
npm run test:all

# Lint (ESLint — zéro warning toléré)
npm run lint

# Format (Prettier)
npm run format

# Build production (génère les installeurs Windows dans src-tauri/target/release/bundle/)
npm run build

# Mise à jour des données de référence (APL, PTZ, taux...)
npm run update-data
```

---

## Structure du projet

```
simubudget/
├── src/                        # Frontend React + TypeScript
├── src-tauri/                  # Backend Rust + Tauri
│   ├── src/                    # Code Rust
│   ├── migrations/             # Migrations SQLite
│   ├── Cargo.toml
│   └── tauri.conf.json
├── package.json
├── tailwind.config.js
├── tsconfig.json
└── vite.config.ts
```

Pour la structure détaillée de chaque dossier, voir [[07_Architecture_frontend]] et [[08_Architecture_backend_tauri]].

---

## Configuration de l'environnement

### Variables d'environnement (développement)

Créer un fichier `.env.local` à la racine (non commité) :

```env
# Clé API Claude pour l'assistant (optionnel — fallback Ollama si absent)
VITE_ANTHROPIC_API_KEY=sk-ant-...
```

En production, la clé API est stockée dans le gestionnaire de secrets de l'OS via le plugin Tauri Stronghold. Elle n'est **jamais** stockée en clair dans SQLite ou dans le code.

### Configuration VS Code

Le dépôt inclut un fichier `.vscode/extensions.json` avec les extensions recommandées :

- `rust-lang.rust-analyzer` — IntelliSense Rust
- `tauri-apps.tauri-vscode` — Intégration Tauri
- `bradlc.vscode-tailwindcss` — Autocomplétion TailwindCSS
- `esbenp.prettier-vscode` — Formatage automatique
- `dbaeumer.vscode-eslint` — Lint en temps réel

---

## Conventions de code

### Nommage

| Élément | Convention | Exemple |
|---|---|---|
| Composants React | PascalCase | `ScoreGauge`, `DebtGauge` |
| Hooks | camelCase + préfixe `use` | `useCalculator`, `usePurchase` |
| Stores Zustand | camelCase + suffixe `Store` | `profileStore`, `purchaseStore` |
| Fonctions Rust | snake_case | `monthly_payment`, `calculate_ptz` |
| Structs Rust | PascalCase | `PurchaseInput`, `PtzResult` |
| Constantes | SCREAMING_SNAKE_CASE | `MAX_LOAN_DURATION`, `HCSF_THRESHOLD` |
| Fichiers React | kebab-case | `buy-vs-rent-chart.tsx` |
| Fichiers Rust | snake_case | `purchase.rs` |

### Règles absolues

- Zéro `any` TypeScript — ESLint refuse avec une erreur
- Zéro `unsafe` Rust — règle de linting activée
- Zéro `console.log` dans le code livré — utiliser le logger Rust ou un hook de dev
- Tous les calculs financiers en Rust uniquement — jamais en TypeScript
- Arrondir uniquement à l'affichage, jamais dans les calculs intermédiaires

### En-tête obligatoire dans chaque fichier

Chaque fichier créé ou modifié porte un en-tête standardisé avec le nom du fichier, l'auteur et un changelog :

```typescript
// =============================================================================
// Fichier  : src/components/Dashboard/ScoreGauge.tsx
// Auteur   : KREMER Régis
// Desc.    : Jauge circulaire animée affichant le Score de Santé Financière
// -----------------------------------------------------------------------------
// Changelog :
//   2026-04-26 | KREMER Régis | Création du fichier
// =============================================================================
```

---

## Git hooks

Le projet utilise Husky pour automatiser les vérifications :

- **Pre-commit** : lint + format automatique (`lint-staged`)
- **Pre-push** : `npm run type-check && npm run test:all`

Un push ne peut pas aboutir si les tests Rust ou React échouent.

---

## Données de référence — mise à jour annuelle

Les données embarquées (barèmes APL, zones PTZ, taux crédit...) sont mises à jour manuellement une fois par an avant chaque release annuelle :

```bash
npm run update-data
```

Ce script Python (`scripts/update_all_data.py`) télécharge les nouvelles données depuis les sources officielles et regénère les fichiers TypeScript et Rust correspondants. Voir [[13_Evolutions_prevues]] pour le calendrier prévu.
