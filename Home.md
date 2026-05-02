# SimuBudget — Wiki du projet

SimuBudget est un logiciel de pilotage financier personnel qui fonctionne entièrement en local, sans compte, sans serveur, sans dépendance bancaire. Il ne se contente pas d'afficher des chiffres : il aide à comprendre, à simuler et à décider.

> **La question centrale à laquelle SimuBudget répond :** *"Est-ce que je peux vraiment me permettre ça ?"*

---

## Pourquoi ce wiki existe

Ce wiki est la source de vérité du projet. Il documente à la fois la logique métier (ce que fait l'application et pourquoi), l'architecture technique (comment c'est construit) et les décisions prises en cours de route.

Il s'adresse aux développeurs qui rejoignent le projet, mais aussi à toute personne qui veut comprendre ce que SimuBudget cherche à accomplir.

---

## Navigation

### Produit et logique métier

- [[01_Vision_et_objectifs]] — Pourquoi SimuBudget existe et à qui il s'adresse
- [[02_Logique_metier_budget]] — Comment le budget est structuré et calculé
- [[03_Systeme_enveloppes_detaille]] — Le cœur du système : les enveloppes budgétaires
- [[04_Gestion_depenses_detaille]] — Comment les dépenses sont enregistrées et traitées
- [[05_Modele_de_donnees]] — Les structures de données au cœur de l'application
- [[06_Flux_de_donnees]] — Comment l'information circule de la saisie à l'affichage

### Architecture technique

- [[07_Architecture_frontend]] — React, TypeScript, Zustand, TailwindCSS
- [[08_Architecture_backend_tauri]] — Rust, Tauri, SQLite, calculs financiers
- [[09_Stores_et_logique_metier]] — Zustand en détail : stores, actions, sélecteurs
- [[14_Diagrammes_architecture]] — Schémas visuels des flux et de l'architecture globale
- [[15_Stores_zustand_detail]] — Détail complet des stores et de la logique métier

### Fonctionnalités avancées

- [[10_Systeme_recommandations]] — Alertes, suggestions et règles métier
- [[13_Evolutions_prevues]] — Roadmap et fonctionnalités à venir

### Mise en production et développement

- [[11_Systeme_update_et_release]] — Pipeline de release et mise à jour automatique
- [[12_Installation_et_developpement]] — Lancer l'environnement de développement
- [[16_Updater_securite]] — Sécurité du système de mise à jour

---

## En deux phrases

SimuBudget prend vos revenus, soustrait vos charges fixes, et vous aide à répartir intelligemment ce qui reste. À chaque dépense, vous savez instantanément où vous en êtes — et ce que vous pouvez encore vous permettre.
