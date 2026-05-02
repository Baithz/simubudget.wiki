# 02 — Logique métier du budget

## La structure en trois niveaux

Tout dans SimuBudget repose sur une logique simple mais rigoureuse. Le budget est structuré en trois niveaux qui s'enchaînent :

```
Revenus
  − Charges fixes
  = Reste à vivre
        → réparti en enveloppes de dépenses variables
```

Ce n'est pas une nouveauté conceptuelle — c'est exactement ce que font les gens qui gèrent bien leur argent. SimuBudget rend ce mécanisme explicite, visuel et automatique.

---

## Niveau 1 — Les revenus

Les revenus regroupent tout ce qui entre dans le budget chaque mois :

- Salaire net mensuel (ou brut avec calcul net automatique)
- Primes annuelles lissées sur 12 mois
- Revenus variables (moyenne, min, max)
- Allocations (CAF, chômage, AAH, RSA...)
- Pensions reçues
- Revenus locatifs
- Autres revenus réguliers

**Point important :** les primes annuelles sont automatiquement lissées. Une prime de 2 400 € en décembre devient 200 €/mois dans le calcul — parce que c'est la réalité budgétaire, même si le virement arrive une fois par an.

---

## Niveau 2 — Les charges fixes

Les charges fixes sont les dépenses incompressibles, celles qui partent chaque mois quoi qu'il arrive :

- Loyer charges comprises (ou mensualité de crédit immobilier)
- Crédits en cours (auto, conso, revolving)
- Abonnements fixes (téléphone, internet, streaming...)
- Assurances (habitation, auto, santé complémentaire)
- Frais de garde d'enfants
- Pension alimentaire versée
- Charges bancaires

Ces dépenses sont soustraites **en premier**, avant toute répartition. Ce qui reste après elles, c'est le budget réellement disponible.

---

## Niveau 3 — Le reste à vivre et les enveloppes

Le reste à vivre est le montant disponible après toutes les charges fixes :

```
reste_a_vivre = total_revenus − total_charges_fixes
```

Ce montant est ensuite réparti librement en **enveloppes** : alimentation, transport, loisirs, santé, habillement, épargne...

**La règle fondamentale :**

```
somme(enveloppes) ≤ reste_a_vivre
```

Si la somme des enveloppes dépasse le reste à vivre, SimuBudget le signale immédiatement. Il n'y a pas d'enveloppe possible dans le rouge sans que l'application en avertisse clairement.

---

## Exemple complet

Voici un exemple concret avec le profil de Lucas (26 ans, CDD, Lyon) :

| Élément | Montant |
|---|---|
| Salaire net | 1 800 € |
| Allocations | 0 € |
| **Total revenus** | **1 800 €** |
| Loyer CC | 650 € |
| Téléphone | 20 € |
| Assurance habitation | 15 € |
| **Total charges fixes** | **685 €** |
| **Reste à vivre** | **1 115 €** |

Répartition en enveloppes :

| Enveloppe | Budget alloué |
|---|---|
| Alimentation | 300 € |
| Transport | 120 € |
| Loisirs | 150 € |
| Santé | 50 € |
| Épargne | 200 € |
| Divers | 295 € |
| **Total enveloppes** | **1 115 €** |

Lucas voit immédiatement : il a 1 115 € à répartir, et il les a tous affectés. Chaque dépense viendra réduire l'enveloppe correspondante. À n'importe quel moment du mois, il sait combien il lui reste dans chaque catégorie.

---

## Le reste à vivre RÉEL

SimuBudget ne se contente pas du calcul basique `revenus − loyer`. Il intègre aussi les **aides sociales** (APL, Prime d'activité, allocations familiales) qui augmentent le budget disponible, et des estimations automatiques pour les charges variables souvent oubliées :

```
Reste à vivre réel =
  Revenus nets
  + Aides (APL, Prime d'activité, allocations...)
  − Loyer CC (ou mensualité crédit + charges copro)
  − Crédits en cours
  − Alimentation estimée (selon composition familiale)
  − Transport estimé (selon mode et distance)
  − Téléphonie, assurances, charges fixes diverses
  = Reste à vivre réel disponible
```

Cette approche peut surprendre au premier abord — l'alimentation et le transport dans les charges fixes ? Non, ils restent dans les enveloppes. Mais SimuBudget peut **estimer** ce qu'ils coûteront selon le profil, pour aider l'utilisateur à voir si son reste à vivre est vraiment viable, même avant qu'il saisisse ses propres chiffres.

---

## Règles de calcul (pour les développeurs)

- Tous les calculs financiers sont implémentés **uniquement en Rust** dans `src-tauri/src/calculator/`
- Les montants sont stockés en **centimes entiers** (`i64`) dans SQLite — jamais en euros flottants
- Les calculs intermédiaires utilisent du `f64` mais on n'arrondit **qu'à l'affichage**
- Les taux (APL, Prime d'activité...) sont exprimés en décimal dans le code (`0.38` pour 38 %) et convertis en pourcentage côté UI
