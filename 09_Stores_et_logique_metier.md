# 09 — Stores et logique métier

## Pourquoi Zustand

Zustand a été choisi pour la gestion d'état global, en alternative à Redux. Les raisons :

- **Boilerplate minimal** — pas de reducers, d'actions creators ou de selectors séparés à maintenir
- **TypeScript-first** — typage naturel sans configuration supplémentaire
- **Re-renders sélectifs** — un composant ne se re-rend que si la partie du store qu'il utilise change
- **Middleware `persist`** — persistance localStorage en développement, SQLite via bridge Tauri en production
- **Bundle < 1 kB gzippé** — sans impact sur les performances

---

## Vue d'ensemble des stores

SimuBudget utilise cinq stores Zustand distincts, chacun avec une responsabilité claire :

| Store | Fichier | Responsabilité |
|---|---|---|
| `profileStore` | `store/profileStore.ts` | Profil utilisateur, revenus, charges, situation familiale |
| `simulationStore` | `store/simulationStore.ts` | Résultat de la simulation en cours (SSF, reste à vivre, alertes) |
| `purchaseStore` | `store/purchaseStore.ts` | Données et résultat de la simulation d'achat immobilier |
| `scenarioStore` | `store/scenarioStore.ts` | Scénarios de vie et projections temporelles |
| `uiStore` | `store/uiStore.ts` | État de l'interface (dark mode, onglet actif, modales...) |

---

## profileStore

C'est le store central. Il contient tout ce qui décrit la situation financière et personnelle de l'utilisateur.

```typescript
// store/profileStore.ts
import { create } from "zustand";
import { persist } from "zustand/middleware";
import type { UserProfile } from "@types/profile";

interface ProfileStore {
  profile: UserProfile | null;
  setProfile: (p: UserProfile) => void;
  updateField: <K extends keyof UserProfile>(key: K, value: UserProfile[K]) => void;
  reset: () => void;
}

export const useProfileStore = create<ProfileStore>()(
  persist(
    (set) => ({
      profile: null,
      setProfile: (profile) => set({ profile }),
      updateField: (key, value) =>
        set((s) => ({
          profile: s.profile ? { ...s.profile, [key]: value } : null,
        })),
      reset: () => set({ profile: null }),
    }),
    { name: "simubudget-profile" }
  )
);
```

Chaque modification du profil déclenche automatiquement un recalcul via `simulationStore`.

---

## simulationStore

Contient le résultat de la dernière simulation effectuée. Il est recalculé automatiquement à chaque modification significative du profil.

```typescript
interface SimulationStore {
  result: SimulationResult | null;
  isCalculating: boolean;
  error: string | null;
  calculate: (profile: UserProfile) => Promise<void>;
}
```

La fonction `calculate` appelle `invoke("calculate_budget", { profile })` et stocke le résultat.

---

## La fonction clé : `getEnvelopeStatus`

C'est la fonction la plus utilisée dans toute l'application. Elle calcule en temps réel l'état d'une enveloppe à partir des dépenses enregistrées.

```typescript
// Dans le store ou un hook dédié
function getEnvelopeStatus(category: string): EnvelopeStatus {
  const envelope = envelopes.find(e => e.category === category);
  if (!envelope) return { status: 'unknown', planned: 0, real: 0, remaining: 0, ratio: 0 };

  const planned = envelope.plannedAmount;
  const real = expenses
    .filter(e => e.category === category && e.type === 'real')
    .reduce((sum, e) => sum + (e.realAmount ?? 0), 0);
  
  const remaining = planned - real;
  const ratio = planned > 0 ? real / planned : 0;

  const status: EnvelopeStatus['status'] =
    ratio >= 1.0 ? 'exceeded' :
    ratio >= 0.7 ? 'warning' :
    'normal';

  return { status, planned, real, remaining, ratio };
}
```

---

## purchaseStore

Gère l'état complet de la simulation d'achat immobilier, qui est plus complexe que la simulation budget car elle comporte plusieurs onglets et des recalculs interdépendants.

```typescript
interface PurchaseStore {
  input: PurchaseInput;
  result: PurchaseResult | null;
  isCalculating: boolean;
  
  setPropertyPrice: (price: number) => void;
  setDownPayment: (amount: number) => void;
  setDuration: (years: number) => void;
  setCity: (city: string) => void;
  // ... autres setters
  
  simulate: () => Promise<void>;  // Appelle invoke("simulate_purchase")
  reset: () => void;
}
```

Le debounce est géré côté composant (hook `useDebounce`) pour éviter un appel Rust à chaque frappe sur un champ de saisie.

---

## scenarioStore

Permet de sauvegarder et d'activer des scénarios de vie (naissance d'un enfant, perte d'emploi, déménagement...) pour projeter l'impact financier dans le temps.

```typescript
interface ScenarioStore {
  scenarios: Scenario[];
  activeScenario: Scenario | null;
  projections: Projection[];
  
  addScenario: (s: Scenario) => void;
  activateScenario: (id: string) => Promise<void>;
  runProjection: (months: 6 | 12 | 24) => Promise<void>;
}
```

---

## uiStore

Gère tout l'état de l'interface qui n'est pas lié aux données financières : mode sombre, onglet actif, état des modales, etc.

```typescript
interface UiStore {
  darkMode: boolean;
  activeTab: 'dashboard' | 'housing' | 'scenarios' | 'assistant';
  housingMode: 'location' | 'purchase' | 'colocation';
  
  toggleDarkMode: () => void;
  setActiveTab: (tab: UiStore['activeTab']) => void;
  setHousingMode: (mode: UiStore['housingMode']) => void;
}
```

---

## Bonnes pratiques

Ces règles s'appliquent à tous les stores :

1. **Ne jamais dupliquer les calculs** — si `getEnvelopeStatus` existe dans le store, les composants ne recalculent pas eux-mêmes
2. **Centraliser la logique métier** — un composant ne doit pas contenir de logique financière
3. **Typage strict** — chaque store est entièrement typé, aucun `any`
4. **Immutabilité** — les mises à jour se font toujours via `set(state => ({ ...state, ... }))`, jamais en mutation directe
5. **Séparation des responsabilités** — le UI store ne contient jamais de données financières, et inversement

---

## Voir aussi

- [[06_Flux_de_donnees]] — Comment les stores s'intègrent dans le flux complet
- [[15_Stores_zustand_detail]] — Détail approfondi de chaque store avec exemples complets
