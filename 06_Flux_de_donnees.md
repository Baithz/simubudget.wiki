# 06 — Flux de données

## Vue d'ensemble

SimuBudget suit un flux unidirectionnel : l'utilisateur agit sur l'interface, l'action met à jour un store Zustand, le store déclenche un calcul (en Rust via Tauri ou directement en JS pour les calculs simples), et le résultat est affiché immédiatement.

```
Utilisateur
    ↓  (saisie, clic, slider)
Interface React
    ↓  (appel d'action)
Hooks / Actions
    ↓  (mise à jour du store)
Store Zustand
    ↓  (calcul métier)
Moteur Rust (via invoke) ← pour les calculs financiers
    ↓  (résultat)
Store Zustand (mise à jour du résultat)
    ↓  (re-render)
Interface React
```

---

## Les quatre étapes en détail

### 1. Saisie

L'utilisateur interagit avec l'interface : il tape un montant, déplace un slider, choisit une catégorie, ajoute une dépense. Chaque interaction est captée par un composant React.

**Principe UX fondamental :** il n'y a pas de bouton "Valider" pour les actions simples. Chaque modification déclenche immédiatement le recalcul. Le feedback est visible en moins de 200 ms.

### 2. Mise à jour du store

L'action passe par un hook (`useCalculator`, `usePurchase`, `useProfile`...) qui appelle une action Zustand. Le store est mis à jour de façon optimiste — l'interface reflète le changement avant même que le calcul côté Rust soit terminé pour les opérations légères.

### 3. Calcul métier

Pour tout calcul financier significatif (reste à vivre, SSF, APL, mensualité de crédit, PTZ...), le store appelle le backend Rust via `invoke()`.

```typescript
// Exemple : recalcul du budget après modification du profil
const result = await invoke<SimulationResult>("calculate_budget", {
  profile: currentProfile,
});
```

Le backend Rust effectue le calcul avec des `f64`, applique les formules métier, et renvoie un `SimulationResult` sérialisé en JSON.

### 4. Affichage du résultat

Le résultat est stocké dans le store (`simulationStore`) et les composants qui s'y abonnent se re-rendent automatiquement. L'utilisateur voit le nouveau reste à vivre, le nouveau score SSF, les nouvelles alertes — sans aucune action supplémentaire de sa part.

---

## Flux spécifique : ajout d'une dépense

```
Utilisateur saisit : "Courses Lidl — 78 € — Alimentation"
    ↓
Composant ExpenseForm → appelle useExpenses().addExpense(...)
    ↓
expenseStore.addExpense({ category: 'alimentation', realAmount: 7800, type: 'real', ... })
    ↓
Recalcul automatique de getEnvelopeStatus('alimentation')
    ↓
EnvelopeCard re-render : "Alimentation — 322 € restants (80 %)" → 🟠 Orange
    ↓
Si dépassement : alerte générée → AlertList re-render
```

---

## Flux spécifique : simulation d'achat immobilier

Le flux de simulation est plus lourd car il implique plusieurs calculs Rust en chaîne.

```
Utilisateur modifie le slider "Durée : 20 ans → 22 ans"
    ↓
PurchaseForm → debouncedUpdate (150 ms) → purchaseStore.setDuration(22)
    ↓
invoke("simulate_purchase", { input: purchaseInput })
    ↓
[Rust] monthly_payment() → notary_fees() → calculate_ptz() → debt_ratio() → disposable_income()
    ↓
Résultat : PurchaseResult JSON
    ↓
purchaseStore.setResult(result)
    ↓
Re-render simultané :
  - DebtGauge : 36.8% → 34.1% (rouge → orange)
  - MonthlyPayment : 1 210 € → 1 105 €
  - TotalCost : affichage mis à jour
  - Alerts : l'alerte HCSF disparaît
```

---

## Debounce sur les sliders

Les sliders (durée de crédit, montant du loyer, salaire...) déclenchent des appels Rust à chaque mouvement. Pour éviter de surcharger le moteur, un debounce de 150 ms est appliqué : l'appel Rust ne part que 150 ms après que l'utilisateur a cessé de bouger le slider.

L'interface, elle, se met à jour immédiatement en mode "optimiste" avec la dernière valeur connue, et le résultat précis arrive dans les 150-200 ms suivants.

---

## Flux de persistance (sauvegarde)

Les données critiques (profil, simulations, scénarios) sont persistées dans SQLite via des commandes Tauri dédiées. La sauvegarde est automatique après chaque modification significative.

```
profileStore.updateField('income.salary', 2100)
    ↓
invoke("save_profile", { profile: updatedProfile })
    ↓
[Rust] db::profile_repo::upsert(profile) → SQLite
    ↓
OK → aucun retour visible (sauvegarde silencieuse)
    ↓
Erreur → toast d'erreur affiché
```

---

## Communication Frontend ↔ Backend

Toute communication entre le frontend React et le backend Rust passe **exclusivement** par des commandes Tauri (`invoke`). Il n'y a pas d'autre canal : pas de websocket, pas d'API REST locale, pas d'accès direct à SQLite depuis le JS.

Cette contrainte est intentionnelle. Elle garantit que :
1. Tout calcul financier est fait en Rust (précision)
2. L'accès aux fichiers système est contrôlé par les permissions Tauri
3. Le code TypeScript ne peut pas contourner la logique métier Rust

Voir [[07_Architecture_frontend]] et [[08_Architecture_backend_tauri]] pour les détails d'implémentation.
