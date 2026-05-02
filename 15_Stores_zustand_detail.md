# 15 — Stores Zustand — Détail complet

## Principe général

Zustand centralise tout l'état global de SimuBudget. La règle est simple : **un composant ne doit jamais contenir de logique métier**. Il appelle une action de store, le store fait le travail, le composant affiche le résultat.

Chaque store a une responsabilité unique et ne communique avec les autres qu'à travers des actions explicites.

---

## profileStore

**Fichier :** `src/store/profileStore.ts`

C'est le store le plus important. Il contient la situation financière et personnelle de l'utilisateur. Toute modification ici déclenche un recalcul complet dans `simulationStore`.

```typescript
import { create } from "zustand";
import { persist } from "zustand/middleware";
import type { UserProfile } from "@types/profile";

interface ProfileStore {
  profile: UserProfile | null;
  isLoaded: boolean;
  
  // Actions
  setProfile: (p: UserProfile) => void;
  updateField: <K extends keyof UserProfile>(key: K, value: UserProfile[K]) => void;
  loadFromDB: (id: string) => Promise<void>;
  saveToDB: () => Promise<void>;
  reset: () => void;
}

export const useProfileStore = create<ProfileStore>()(
  persist(
    (set, get) => ({
      profile: null,
      isLoaded: false,

      setProfile: (profile) => set({ profile, isLoaded: true }),

      updateField: (key, value) =>
        set((s) => ({
          profile: s.profile ? { ...s.profile, [key]: value } : null,
        })),

      loadFromDB: async (id) => {
        const profile = await invoke<UserProfile>("load_profile", { id });
        set({ profile, isLoaded: true });
      },

      saveToDB: async () => {
        const { profile } = get();
        if (profile) await invoke("save_profile", { profile });
      },

      reset: () => set({ profile: null, isLoaded: false }),
    }),
    { name: "simubudget-profile" }
  )
);
```

---

## simulationStore

**Fichier :** `src/store/simulationStore.ts`

Contient le résultat de la dernière simulation budgétaire. Il est recalculé automatiquement à chaque modification significative du profil (via un `useEffect` dans le composant racine ou via un middleware Zustand).

```typescript
interface SimulationStore {
  result: SimulationResult | null;
  isCalculating: boolean;
  error: string | null;
  lastCalculatedAt: Date | null;

  calculate: (profile: UserProfile) => Promise<void>;
  clearError: () => void;
}

export const useSimulationStore = create<SimulationStore>()((set) => ({
  result: null,
  isCalculating: false,
  error: null,
  lastCalculatedAt: null,

  calculate: async (profile) => {
    set({ isCalculating: true, error: null });
    try {
      const result = await invoke<SimulationResult>("calculate_budget", { profile });
      set({ result, isCalculating: false, lastCalculatedAt: new Date() });
    } catch (e) {
      set({ error: String(e), isCalculating: false });
    }
  },

  clearError: () => set({ error: null }),
}));
```

---

## purchaseStore

**Fichier :** `src/store/purchaseStore.ts`

Gère l'état complet de la simulation d'achat immobilier. La simulation est plus complexe car elle comporte plusieurs onglets et des champs interdépendants.

```typescript
interface PurchaseStore {
  input: PurchaseInput;
  result: PurchaseResult | null;
  isCalculating: boolean;

  // Setters granulaires (pour les composants qui n'utilisent qu'un champ)
  setPropertyPrice: (price: number) => void;
  setDownPayment: (amount: number) => void;
  setDuration: (years: number) => void;
  setCity: (city: string) => void;
  setIsFirstTimeBuyer: (val: boolean) => void;
  setIsNew: (val: boolean) => void;

  // Simulation
  simulate: () => Promise<void>;
  reset: () => void;
}

export const usePurchaseStore = create<PurchaseStore>()((set, get) => ({
  input: defaultPurchaseInput,
  result: null,
  isCalculating: false,

  setPropertyPrice: (price) =>
    set((s) => ({ input: { ...s.input, propertyPrice: price } })),

  setDuration: (years) =>
    set((s) => ({ input: { ...s.input, loanDurationYears: years } })),

  // ... autres setters

  simulate: async () => {
    const { input } = get();
    set({ isCalculating: true });
    try {
      const result = await invoke<PurchaseResult>("simulate_purchase", { input });
      set({ result, isCalculating: false });
    } catch (e) {
      set({ isCalculating: false });
    }
  },

  reset: () => set({ input: defaultPurchaseInput, result: null }),
}));
```

---

## scenarioStore

**Fichier :** `src/store/scenarioStore.ts`

Gère les scénarios de vie et les projections temporelles.

```typescript
interface ScenarioStore {
  scenarios: Scenario[];
  activeScenario: Scenario | null;
  projections: Projection[];
  projectionHorizon: 6 | 12 | 24;

  addScenario: (s: Omit<Scenario, 'id'>) => void;
  removeScenario: (id: string) => void;
  activateScenario: (id: string) => Promise<void>;
  setHorizon: (months: 6 | 12 | 24) => void;
  runProjection: () => Promise<void>;
}
```

---

## uiStore

**Fichier :** `src/store/uiStore.ts`

Gère uniquement l'état de l'interface. Aucune donnée financière ici.

```typescript
interface UiStore {
  darkMode: boolean;
  activeTab: 'dashboard' | 'housing' | 'scenarios' | 'assistant' | 'settings';
  housingMode: 'location' | 'purchase' | 'colocation';
  purchaseTab: 'bien' | 'financement' | 'aides' | 'resultats' | 'comparaison';
  sidebarOpen: boolean;

  toggleDarkMode: () => void;
  setActiveTab: (tab: UiStore['activeTab']) => void;
  setHousingMode: (mode: UiStore['housingMode']) => void;
  setPurchaseTab: (tab: UiStore['purchaseTab']) => void;
  toggleSidebar: () => void;
}

export const useUiStore = create<UiStore>()(
  persist(
    (set) => ({
      darkMode: false,
      activeTab: 'dashboard',
      housingMode: 'location',
      purchaseTab: 'bien',
      sidebarOpen: true,

      toggleDarkMode: () =>
        set((s) => {
          const dark = !s.darkMode;
          document.documentElement.classList.toggle('dark', dark);
          return { darkMode: dark };
        }),

      setActiveTab: (activeTab) => set({ activeTab }),
      setHousingMode: (housingMode) => set({ housingMode }),
      setPurchaseTab: (purchaseTab) => set({ purchaseTab }),
      toggleSidebar: () => set((s) => ({ sidebarOpen: !s.sidebarOpen })),
    }),
    { name: "simubudget-ui" }
  )
);
```

---

## La fonction `getEnvelopeStatus` en détail

C'est la fonction la plus appelée dans toute l'application. Elle est stable, pure (pas d'effet de bord) et testée exhaustivement.

```typescript
export interface EnvelopeStatus {
  status: 'normal' | 'warning' | 'exceeded' | 'unknown';
  planned: number;    // En centimes
  real: number;       // En centimes
  remaining: number;  // En centimes (peut être négatif)
  ratio: number;      // 0.0 à N (peut dépasser 1.0)
}

function getEnvelopeStatus(category: string): EnvelopeStatus {
  const envelope = envelopes.find((e) => e.category === category);
  if (!envelope) return { status: 'unknown', planned: 0, real: 0, remaining: 0, ratio: 0 };

  const planned = envelope.plannedAmount;
  
  const real = expenses
    .filter((e) => e.category === category && e.type === 'real')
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

## Bonnes pratiques applicables à tous les stores

1. **Ne pas dupliquer les calculs** — si une valeur est dérivée d'une autre, elle se calcule à la demande (selector), pas en stockant les deux
2. **Mises à jour immuables** — toujours `{ ...state, key: newValue }`, jamais de mutation directe
3. **Typage strict** — chaque interface de store est entièrement typée
4. **Actions nommées explicitement** — `setPropertyPrice` plutôt que `update`
5. **Persistance sélective** — seuls les stores `profileStore` et `uiStore` sont persistés en localStorage (dev). En production, le profil passe par SQLite via `saveToDB`
