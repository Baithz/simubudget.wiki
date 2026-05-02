# 04 — Gestion des dépenses

## Ce qu'est une dépense dans SimuBudget

Une dépense est l'événement de base du système. Chaque fois qu'on enregistre une dépense, elle vient réduire le budget de l'enveloppe correspondante. C'est le mécanisme central : saisir → catégoriser → voir l'impact immédiatement.

---

## Structure d'une dépense

Chaque dépense est un objet avec les champs suivants :

| Champ | Type | Description |
|---|---|---|
| `id` | string | Identifiant unique généré automatiquement |
| `montant` | number | Valeur en euros (stockée en centimes en base) |
| `catégorie` | string | L'enveloppe à laquelle elle est rattachée |
| `date` | Date | Date de la dépense (pas forcément aujourd'hui) |
| `type` | `'real'` ou `'planned'` | Dépense effective ou dépense simulée |
| `label` | string | Description libre (optionnelle mais recommandée) |

---

## Dépense réelle vs dépense prévue

C'est l'une des distinctions les plus importantes de SimuBudget.

### Dépense réelle (`type: 'real'`)
C'est une dépense qui a eu lieu. Elle a un impact immédiat et définitif sur l'enveloppe. Exemple : les courses du samedi, le plein d'essence, l'abonnement Netflix prélevé.

### Dépense prévue (`type: 'planned'`)
C'est une dépense anticipée, qu'on sait ou qu'on pense devoir faire. Elle permet de simuler l'impact avant de dépenser. Exemple : un week-end prévu dans deux semaines, un achat électronique envisagé, les courses de fin de mois estimées.

**L'intérêt concret :** si Lucas pense à prendre un billet de train à 85 €, il peut l'ajouter en "prévu" dans son enveloppe Transport et voir immédiatement si ça passe dans le budget du mois — sans avoir encore rien dépensé.

---

## Règles métier

### Une dépense doit toujours être catégorisée

Sans catégorie, une dépense ne peut pas être traitée. L'application interdit l'enregistrement d'une dépense sans enveloppe assignée. Si l'utilisateur hésite, il y a toujours une enveloppe "Divers" disponible.

### L'impact est immédiat

Dès qu'une dépense réelle est enregistrée, le restant de l'enveloppe correspondante est recalculé. Il n'y a pas de bouton "valider" ou "rafraîchir" — le changement s'affiche en temps réel.

### La date peut être dans le passé ou le futur

On peut enregistrer une dépense oubliée d'il y a quelques jours (type réel, date passée) ou une dépense anticipée (type prévu, date future). Le système les traite différemment selon le type, pas selon la date.

---

## Exemple d'impact sur une enveloppe

Enveloppe **Loisirs** — Budget : 150 €

| Type | Dépense | Montant | Restant |
|---|---|---|---|
| — | (début du mois) | — | 150 € |
| Réel | Cinéma — 12 € | −12 € | 138 € |
| Réel | Restaurant avec amis — 35 € | −35 € | 103 € |
| Prévu | Week-end prévu — 80 € | −80 € | 23 € |

À ce stade, le week-end n'a pas encore eu lieu, mais Lucas peut déjà voir qu'il ne lui restera que 23 € de loisirs si ce week-end se concrétise. Il peut décider d'annuler, de réduire, ou d'ajuster une autre enveloppe.

---

## Import automatique depuis un relevé bancaire

En version avancée, SimuBudget peut importer un fichier CSV exporté depuis une banque. Les formats supportés incluent :

- Boursorama, BNP, Crédit Agricole, LCL, Société Générale
- Format CSV générique (colonnes configurables)

À l'import, les transactions sont **catégorisées automatiquement** par mots-clés. Par exemple, une transaction avec le libellé "LIDL" est automatiquement classée en Alimentation. L'utilisateur peut corriger les catégories détectées avant de valider.

Cette fonctionnalité réduit considérablement la saisie manuelle pour les utilisateurs réguliers.

---

## Détection d'anomalies

Le système peut signaler des comportements inhabituels :

- Une dépense nettement supérieure à la moyenne de la catégorie
- Un abonnement qui continue à être prélevé et qu'on avait peut-être oublié
- Un prélèvement en doublon (même montant, même créancier, à quelques jours d'intervalle)
- Une tendance de dérive sur plusieurs mois ("tes dépenses transport ont augmenté de 40 % en 3 mois")

Ces alertes sont générées par le système de recommandations, décrit dans [[10_Systeme_recommandations]].
