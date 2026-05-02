# 03 — Système des enveloppes

## Pourquoi les enveloppes

Gérer un budget global en une seule masse est difficile. Quand il reste 800 € après les charges fixes, la question "est-ce que je peux m'offrir ce resto à 40 € ?" n'a pas de réponse claire. Est-ce que j'ai déjà trop dépensé ce mois-ci ? Est-ce que j'ai assez pour les courses qui arrivent ?

Les enveloppes répondent à ce problème en **découpant le budget en parties maîtrisables**, une par catégorie de dépense. La question devient : "est-ce qu'il me reste assez dans mon enveloppe Loisirs ?" La réponse est immédiate.

L'idée est ancienne — certains le faisaient avec des enveloppes physiques en papier. SimuBudget la rend numérique, automatique et visuelle.

---

## Ce qu'est une enveloppe

Une enveloppe représente un **budget alloué à une catégorie de dépense variable** pour le mois en cours.

Elle contient trois informations :

| Information | Description |
|---|---|
| `plannedAmount` | Le budget prévu pour ce mois |
| `realAmount` | Le total des dépenses réelles enregistrées |
| `restant` | Ce qu'il reste = prévu − réel |

```
restant = plannedAmount − realAmount
```

---

## Les catégories types

SimuBudget propose un ensemble de catégories prédéfinies, mais l'utilisateur peut les personnaliser :

- **Alimentation** — courses, supermarché, épicerie
- **Transport** — carburant, transports en commun, stationnement
- **Loisirs** — sorties, restaurants, cinéma, voyages
- **Santé** — pharmacie, médecin, optique
- **Habillement** — vêtements, chaussures, accessoires
- **Maison** — bricolage, décoration, petit équipement
- **Épargne** — versement mensuel vers l'épargne
- **Divers** — tout ce qui ne rentre pas ailleurs

---

## Les trois états d'une enveloppe

Chaque enveloppe a une couleur qui évolue en fonction de la consommation :

| État | Seuil | Couleur | Ce que ça signifie |
|---|---|---|---|
| Confortable | < 70 % consommé | 🟢 Vert | Tout va bien, marge suffisante |
| Vigilance | 70 % à 100 % consommé | 🟠 Orange | L'enveloppe se remplit, à surveiller |
| Dépassement | > 100 % consommé | 🔴 Rouge | Le budget alloué est dépassé |

Ces seuils sont calculés par la fonction `getEnvelopeStatus(category)` dans le store Zustand. Voir [[15_Stores_zustand_detail]] pour le détail.

---

## Exemple pas à pas

Scénario : Lucas a alloué **400 €** à son enveloppe Alimentation pour le mois.

| Jour | Dépense | Cumul consommé | Restant | État |
|---|---|---|---|---|
| 3 jan | Courses Lidl — 62 € | 62 € | 338 € | 🟢 15 % |
| 10 jan | Courses Carrefour — 78 € | 140 € | 260 € | 🟢 35 % |
| 17 jan | Courses + marché — 95 € | 235 € | 165 € | 🟢 59 % |
| 22 jan | Courses Leclerc — 110 € | 345 € | 55 € | 🟠 86 % |
| 28 jan | Livraison repas — 35 € | 380 € | 20 € | 🟠 95 % |
| 30 jan | Courses de fin de mois — 45 € | 425 € | **−25 €** | 🔴 106 % |

Au 30 janvier, l'enveloppe est dépassée de 25 €. SimuBudget l'indique clairement. Lucas sait qu'il devra ajuster l'enveloppe du mois prochain à la hausse, ou être plus vigilant sur ses courses.

---

## La règle d'équilibre global

La somme de toutes les enveloppes ne peut pas dépasser le reste à vivre :

```
alimentation(400) + transport(150) + loisirs(150) + santé(50) + épargne(200) + divers(165)
= 1 115 € = reste_a_vivre
```

Si l'utilisateur essaie d'allouer plus que le reste à vivre, l'application le signale. On ne peut pas dépenser de l'argent qu'on n'a pas — SimuBudget ne laisse pas faire.

---

## Enveloppes prévues vs dépenses réelles

SimuBudget distingue deux types de montants dans chaque enveloppe :

- **Prévu** (`plannedAmount`) — le budget défini en début de mois
- **Réel** (`realAmount`) — les dépenses effectivement enregistrées

Cette distinction permet de **simuler avant d'agir**. On peut ajouter une dépense prévue (par exemple, un billet de train qu'on envisage d'acheter) et voir immédiatement l'impact sur le restant de l'enveloppe, avant même de dépenser.

C'est l'une des différences fondamentales entre SimuBudget et un simple relevé bancaire : on agit **en anticipation**, pas seulement en constat.

---

## Comportement en fin de mois

À la fin du mois, le système calcule le bilan par enveloppe :

- Enveloppes en positif → économies potentielles à reporter ou à épargner
- Enveloppes en négatif → dépassements à analyser et à corriger le mois suivant

Ces données alimentent le **système de recommandations** (voir [[10_Systeme_recommandations]]) qui propose des ajustements concrets.
