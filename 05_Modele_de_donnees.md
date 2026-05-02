# 05 — Modèle de données

## Vue d'ensemble

SimuBudget s'organise autour de quatre entités principales : le profil utilisateur, les enveloppes, les dépenses et les simulations. Voici leur structure complète, telle qu'elle est implémentée en TypeScript côté frontend et sérialisée vers Rust côté backend.

---

## Profil utilisateur (`UserProfile`)

Le profil est la source de vérité sur la situation financière et personnelle de l'utilisateur.

```typescript
interface UserProfile {
  id: string;
  createdAt: Date;
  updatedAt: Date;

  // Situation personnelle
  situation: 'single' | 'couple' | 'separated' | 'cohabiting';
  employmentType: 'cdi' | 'cdd' | 'freelance' | 'unemployed' | 'retired' | 'other';
  department: string;   // Code département, ex: "69" pour le Rhône
  city: string;
  aplZone: 1 | 2 | 3;  // Calculé automatiquement depuis la ville

  // Revenus
  income: {
    salary: number;            // Net mensuel (en centimes dans SQLite)
    salaryType: 'net' | 'brut';
    bonuses: number;           // Annuel → lissé automatiquement sur 12 mois
    variableIncome: {
      enabled: boolean;
      average: number;
      min: number;
      max: number;
    };
    allocations: AllocationItem[];
    pensionReceived: number;
    rentalIncome: number;
    otherIncome: number;
  };

  // Famille
  children: ChildProfile[];
  partner?: PartnerProfile;

  // Logement actuel
  currentHousing: HousingProfile;

  // Charges fixes
  expenses: {
    credits: CreditItem[];
    phoneInternet: number;
    insurance: InsuranceItem[];
    childcare: number;
    schoolFees: number;
    pensionPaid: number;
    otherFixed: number;
  };

  // Épargne
  savings: {
    monthlyCapacity: number;   // Calculé automatiquement
    currentReserve: number;    // En nombre de mois de charges
    savingsGoal?: number;
  };
}
```

---

## Enfant (`ChildProfile`)

```typescript
interface ChildProfile {
  age: number;
  custodyType: 'full' | 'alternate' | 'none';
  childcareType: 'creche' | 'assistante_maternelle' | 'school' | 'none';
  childcareCost: number;
}
```

---

## Logement (`HousingProfile`)

```typescript
interface HousingProfile {
  type: 'tenant' | 'owner' | 'colocation' | 'hosted';

  // Mode locataire
  rent?: number;                  // Loyer hors charges (HC)
  charges?: number;               // Provision mensuelle pour charges

  // Mode propriétaire
  purchaseLoanMonthly?: number;   // Mensualité crédit immobilier
  condoFees?: number;             // Charges de copropriété
  propertyTax?: number;           // Taxe foncière annuelle
  maintenanceProvision?: number;  // Provision travaux par an

  surface: number;                // Surface en m²
  heatingType: 'collective' | 'individual_gas' | 'individual_electric';
}
```

---

## Enveloppe (`Envelope`)

```typescript
interface Envelope {
  id: string;
  profileId: string;
  category: string;           // ex: "alimentation", "transport", "loisirs"
  plannedAmount: number;      // Budget alloué pour le mois (en centimes)
  month: string;              // Format "YYYY-MM"
  color?: string;             // Couleur personnalisée par l'utilisateur
}
```

---

## Dépense (`Expense`)

```typescript
interface Expense {
  id: string;
  profileId: string;
  category: string;           // Doit correspondre à une enveloppe existante
  plannedAmount?: number;     // Montant prévu (si type = 'planned')
  realAmount?: number;        // Montant réel (si type = 'real')
  date: Date;
  type: 'real' | 'planned';
  label?: string;             // Description libre
  importedFrom?: string;      // "csv_bnp", "csv_ca"... si import bancaire
}
```

---

## Crédit en cours (`CreditItem`)

```typescript
interface CreditItem {
  name: string;               // "Crédit auto", "Prêt étudiant"...
  monthlyPayment: number;     // Mensualité en centimes
  remainingMonths: number;    // Mois restants avant solde
  type: 'immo' | 'auto' | 'conso' | 'revolving';
}
```

---

## Résultat de simulation (`SimulationResult`)

C'est la structure produite par le moteur de calcul Rust et renvoyée au frontend après chaque calcul.

```typescript
interface SimulationResult {
  timestamp: Date;
  profileSnapshot: UserProfile;

  // Résultats principaux
  realDisposableIncome: number;    // Reste à vivre réel (centimes)
  healthScore: number;             // SSF de 0 à 100
  healthLevel: 'critical' | 'fragile' | 'stable' | 'solid' | 'robust';

  // Décomposition
  breakdown: {
    totalIncome: number;
    totalAids: number;
    totalFixed: number;
    totalVariable: number;
    savingsCapacity: number;
  };

  // Aides détectées
  aids: {
    apl: { estimated: number; confidence: 'low' | 'medium' | 'high'; zone: number };
    primeActivite: { estimated: number; eligible: boolean };
    allocFamiliales: number;
    other: AidItem[];
  };

  // Sous-scores SSF
  scores: {
    housingEffort: number;     // Taux d'effort logement
    savings: number;           // Coussin de sécurité
    debt: number;              // Niveau d'endettement
    incomeStability: number;   // Stabilité des revenus
    resilience: number;        // Capacité de rebond
  };

  alerts: Alert[];
  recommendations: Recommendation[];
  projections?: Projection[];
}
```

---

## Stockage SQLite

Les données sont stockées dans un fichier SQLite local (`$APPDATA/simubudget/data.db`). Les montants sont toujours stockés en **centimes entiers** (`INTEGER` / `i64`) pour éviter les erreurs d'arrondi sur les flottants.

```sql
CREATE TABLE profiles (
    id          TEXT PRIMARY KEY,
    name        TEXT NOT NULL DEFAULT 'Mon profil',
    data        TEXT NOT NULL,    -- Profil sérialisé en JSON
    created_at  TEXT NOT NULL,
    updated_at  TEXT NOT NULL
);

CREATE TABLE simulations (
    id          TEXT PRIMARY KEY,
    profile_id  TEXT NOT NULL REFERENCES profiles(id),
    type        TEXT NOT NULL CHECK(type IN ('budget', 'location', 'purchase', 'scenario')),
    input       TEXT NOT NULL,    -- JSON de l'input
    result      TEXT NOT NULL,    -- JSON du résultat
    created_at  TEXT NOT NULL
);
```

Voir [[08_Architecture_backend_tauri]] pour le détail complet des migrations SQLite.
