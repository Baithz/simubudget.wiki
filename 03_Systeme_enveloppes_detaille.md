# Système des enveloppes (détaillé)

## Définition

Une enveloppe représente un budget alloué à une catégorie de dépenses variables.

## Catégories typiques

- alimentation
- transport
- loisirs
- santé
- habillement

## Fonctionnement

Chaque enveloppe possède :

- un montant initial (planned)
- un montant consommé (real)
- un restant (computed)

## Calcul

restant = planned - real

## Règles

- une dépense doit appartenir à une seule enveloppe
- une enveloppe peut être vide
- une enveloppe peut être dépassée

## États

- normal : consommation < 70%
- attention : 70% - 100%
- dépassement : > 100%