# 01 — Vision et objectifs

## Le problème de départ

La plupart des gens savent combien ils gagnent. Peu savent combien ils peuvent **réellement** dépenser. L'écart entre ces deux chiffres, c'est là que naissent les fins de mois difficiles, les découverts surprises, et le stress financier chronique.

Les outils existants n'aident pas vraiment :
- Les applications bancaires montrent le passé, mais ne permettent pas de simuler l'avenir
- Les tableurs maison sont vite abandonnés car trop complexes à maintenir
- Les conseillers budgétaires sont coûteux et peu accessibles
- Les simulateurs en ligne sont limités à un cas précis (crédit, APL) sans vision globale

SimuBudget est né pour répondre à ce vide : un outil qui donne une **vision synthétique, en temps réel, de la réalité financière d'une personne**.

---

## La promesse centrale

> *"Avant de signer quoi que ce soit, simule ici."*

SimuBudget n'est pas un outil de comptabilité. C'est un **copilote financier personnel** qui comprend la réalité française : les aides sociales, les charges invisibles, les situations familiales complexes, et l'incertitude de l'avenir.

---

## Principes directeurs

Ces principes ne sont pas des slogans — ils guident chaque décision de conception.

| Principe | Ce que ça signifie concrètement |
|---|---|
| **Vérité avant confort** | Ne jamais arrondir dans le bon sens pour rassurer l'utilisateur |
| **Concret avant exhaustif** | Un chiffre utile vaut mieux que dix chiffres confus |
| **Local avant générique** | Intégrer les réalités françaises (APL, PTZ, zones, barèmes...) |
| **Proactif avant réactif** | Anticiper les problèmes, pas juste les signaler quand ils arrivent |
| **Simple en surface, puissant en profondeur** | L'interface est accessible, le moteur est expert |

---

## Ce que SimuBudget N'est pas

Pour éviter les malentendus dès le départ :

- ❌ Pas un outil de comptabilité (≠ Quicken, Bankin)
- ❌ Pas un agrégateur bancaire (≠ Linxo, Finary)
- ❌ Pas un conseiller financier réglementé
- ❌ Pas une application de suivi des dépenses passées uniquement

---

## À qui s'adresse SimuBudget

### Lucas, 26 ans — primo-locataire en CDD
Salaire 1 800 €/mois, il veut savoir si l'appartement à 650 € à Lyon est tenable sans se retrouver à sec à la fin du mois. Personne ne lui a jamais montré comment lire un budget réel.

### Nathalie, 38 ans — mère séparée, 2 enfants
CDI à 2 200 € + pension 300 €, garde alternée. Elle veut comprendre l'impact réel d'un déménagement à Tours depuis Paris. Ses charges varient selon les semaines de garde — aucun outil ne prend ça en compte.

### Karim, 44 ans — artisan indépendant
Chiffre d'affaires annuel ~40 000 €, très variable. Il a besoin de savoir s'il peut tenir un crédit immobilier même en période creuse.

### Sophie & Marc, 31 et 33 ans — projet bébé
Deux CDI, propriétaires avec crédit en cours. Ils veulent simuler l'impact d'un congé parental sur 3 scénarios différents.

### Romain & Clara, 35 et 33 ans — projet achat
Locataires depuis 8 ans avec 35 000 € d'apport. Ils veulent savoir ce qu'ils peuvent acheter — et si c'est vraiment mieux que de rester locataires.

---

## Objectifs du logiciel

### Objectifs de base (MVP)
- Donner une vision claire et honnête du budget disponible
- Permettre une répartition intelligente des dépenses variables
- Éviter les dépassements par anticipation
- Aider à prendre des décisions concrètes (louer, acheter, déménager...)

### Objectifs avancés (versions suivantes)
- Simulation financière sur 6, 12, 24 mois
- Modélisation d'événements de vie (naissance, perte d'emploi, séparation...)
- Optimisation des charges et des aides sociales
- Assistant conversationnel intelligent
- Comparaison multi-villes

---

## Philosophie de développement

L'application fonctionne **100% en local**. Aucun compte, aucun serveur, aucune dépendance réseau pour le fonctionnement principal. Les données financières de l'utilisateur ne quittent jamais sa machine.

C'est un choix délibéré, pas une contrainte technique : la confiance de l'utilisateur se gagne en ne lui demandant pas de confier ses données à un tiers.
