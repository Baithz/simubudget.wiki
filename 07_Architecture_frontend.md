# 07 — Architecture frontend

## Stack technologique

| Technologie | Rôle | Version |
|---|---|---|
| React 18 | Framework UI, rendu composants | ^18.3.0 |
| TypeScript | Typage statique strict | ^5.5.0 |
| Zustand | État global (stores) | ^4.5.0 |
| TailwindCSS | Styles utilitaires | ^3.4.0 |
| Framer Motion | Animations et transitions | ^11.3.0 |
| Recharts | Graphes et visualisations | ^2.12.0 |
| React Router (Hash) | Navigation entre écrans | ^6.26.0 |
| Zod | Validation des données | ^3.23.0 |
| dayjs | Manipulation des dates | ^1.11.0 |
| clsx | Classes CSS conditionnelles | ^2.1.0 |

**Important :** le routing utilise `createHashRouter`, pas `createBrowserRouter`. Tauri sert les fichiers via le protocole `tauri://` sans serveur HTTP — le BrowserRouter ne fonctionne pas dans ce contexte.

---

## Structure des dossiers

```
src/
├── components/
│   ├── Dashboard/
│   │   ├── Dashboard.tsx              # Vue principale
│   │   ├── ScoreGauge.tsx             # Jauge SSF animée (SVG + Framer Motion)
│   │   ├── DisposableIncome.tsx       # Reste à vivre central
│   │   ├── BudgetThermometer.tsx      # Décomposition en 5 blocs
│   │   ├── AlertList.tsx              # Alertes triées par priorité
│   │   └── QuickSlider.tsx            # Slider loyer/salaire en accès direct
│   │
│   ├── Housing/
│   │   ├── HousingModule.tsx          # Sélecteur Location / Achat / Colocation
│   │   ├── LocationModule/
│   │   │   ├── LocationForm.tsx
│   │   │   ├── AplEstimate.tsx        # Estimation APL avec marge d'erreur
│   │   │   └── EffortMeter.tsx        # Taux d'effort visuel
│   │   └── PurchaseModule/
│   │       ├── PurchaseForm.tsx       # Onglets Bien / Financement / Aides
│   │       ├── PtzCalculator.tsx      # Affichage PTZ calculé
│   │       ├── LoanSummary.tsx        # Résumé crédit
│   │       ├── DebtGauge.tsx          # Jauge taux d'endettement HCSF
│   │       ├── BuyVsRentChart.tsx     # Graphe comparatif sur 20 ans
│   │       └── PurchaseAlerts.tsx     # Alertes spécifiques achat
│   │
│   ├── Scenarios/
│   │   ├── ScenarioList.tsx
│   │   ├── ScenarioTimeline.tsx       # Timeline drag & drop
│   │   ├── ProjectionChart.tsx        # Courbe reste à vivre
│   │   └── BreakpointIndicator.tsx    # Point de rupture financier
│   │
│   ├── Assistant/
│   │   ├── AssistantChat.tsx          # Interface conversationnelle
│   │   ├── MessageBubble.tsx
│   │   └── SimulateCTA.tsx            # Bouton "Simuler ceci"
│   │
│   ├── Onboarding/
│   │   ├── OnboardingWizard.tsx       # 5 étapes guidées
│   │   └── steps/
│   │
│   └── shared/
│       ├── AlertBadge.tsx             # Badge niveau alerte
│       ├── SliderInput.tsx            # Slider réutilisable
│       ├── InfoTooltip.tsx
│       ├── ColorZone.tsx              # VERT / ORANGE / ROUGE / CRITIQUE
│       ├── CurrencyInput.tsx          # Saisie montant en euros
│       └── LoadingSpinner.tsx
│
├── hooks/
│   ├── useCalculator.ts              # Bridge invoke() → résultats
│   ├── usePurchase.ts                # Simulation achat complète
│   ├── useProfile.ts                 # CRUD profil
│   ├── useScenarios.ts
│   ├── useAlerts.ts                  # Alertes filtrées et triées
│   └── useDebounce.ts                # Debounce pour les sliders
│
├── store/
│   ├── profileStore.ts               # Profil utilisateur
│   ├── simulationStore.ts            # Résultat de simulation courant
│   ├── purchaseStore.ts              # Simulation achat
│   ├── scenarioStore.ts              # Scénarios de vie
│   └── uiStore.ts                    # État UI (dark mode, onglet actif...)
│
├── services/
│   ├── aiService.ts                  # Appels Claude API + fallback Ollama
│   ├── csvParser.ts                  # Import relevés bancaires
│   └── pdfExport.ts                  # Export rapport PDF
│
├── types/
│   ├── profile.ts                    # UserProfile, ChildProfile...
│   ├── simulation.ts                 # BudgetResult, SimulationResult...
│   ├── purchase.ts                   # PurchaseInput, PurchaseResult...
│   ├── alerts.ts                     # Alert, Recommendation...
│   └── scenarios.ts                  # Scenario, Projection...
│
├── data/
│   ├── aplZones.ts                   # Zones et plafonds APL
│   ├── ptzData.ts                    # Zones et plafonds PTZ
│   ├── rentalPrices.ts               # Loyers médians par ville
│   ├── propertyPrices.ts             # Prix m² par ville
│   └── referenceRates.ts             # Taux crédit, inflation...
│
├── utils/
│   ├── formatCurrency.ts             # "1 234 €" — formatage FR
│   ├── formatPercent.ts
│   └── colorZone.ts                  # Couleur selon seuils
│
├── App.tsx
├── main.tsx
└── router.tsx
```

---

## Configuration TypeScript

TypeScript est configuré en mode `strict: true` avec des options supplémentaires pour renforcer la rigueur :

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true
  }
}
```

**Règle absolue :** zéro `any` dans le code. ESLint est configuré pour refuser les `any` explicites avec une erreur (pas un warning).

---

## Design system

### Polices

- **Interface** : Geist (texte courant)
- **Valeurs numériques importantes** : Geist Mono (reste à vivre, score SSF, montants clés)
- **Titres de section** : Cabinet Grotesk

### Palette de couleurs

| Variable CSS | Usage |
|---|---|
| `--color-green` (#22c55e) | Budget sain, état confortable |
| `--color-orange` (#f97316) | Vigilance, approche d'un seuil |
| `--color-red` (#ef4444) | Dépassement, danger |
| `--color-critical` (#991b1b) | Alerte critique, situation d'urgence |

### Principes UX

- **Feedback < 200 ms** sur toute interaction slider
- **Dark mode** natif contrôlé par classe sur `<html>`
- **Progressive disclosure** — les détails existent mais sont cachés par défaut
- **Zéro jargon affiché seul** — "taux d'effort" est toujours accompagné d'une explication

---

## Appel d'une commande Tauri (exemple)

```typescript
import { invoke } from "@tauri-apps/api/core";
import type { SimulationResult } from "@types/simulation";

// Dans un hook ou un store
const result = await invoke<SimulationResult>("calculate_budget", {
  profile: currentProfile,
});
```

Toutes les commandes disponibles sont listées dans [[08_Architecture_backend_tauri]].
