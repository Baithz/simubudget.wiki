# 11 — Système de mise à jour et release

## Vue d'ensemble

SimuBudget intègre un système de mise à jour automatique via le plugin `tauri-plugin-updater`. Quand une nouvelle version est disponible sur GitHub Releases, l'application le détecte au démarrage, propose à l'utilisateur de mettre à jour, télécharge et installe le nouveau binaire — sans intervention manuelle au-delà d'un clic.

---

## Pipeline de release complet

```
1. Développement
   └── git commit + git tag v1.x.x

2. Build
   └── tauri build
       ├── .msi (distribution entreprise / IT)
       └── .nsis (distribution grand public)

3. Signature
   └── tauri signer sign (avec la clé privée)
       └── génère un fichier .sig pour chaque binaire

4. Publication GitHub
   ├── upload des binaires (.msi, .exe)
   ├── upload des fichiers .sig correspondants
   └── upload de latest.json (manifeste de version)

5. Détection automatique par les clients
   └── au prochain lancement de l'application
       → vérification de latest.json
       → si version > version_actuelle : proposition de mise à jour
       → téléchargement + vérification de la signature
       → installation silencieuse
```

---

## Les fichiers de release

### `latest.json`
Manifeste de version hébergé sur GitHub. L'application le consulte au démarrage pour savoir si une mise à jour est disponible.

```json
{
  "version": "1.2.0",
  "notes": "Ajout du module simulation achat immobilier",
  "pub_date": "2026-04-26T10:00:00Z",
  "platforms": {
    "windows-x86_64": {
      "signature": "dW50cnVzdGVkIGNvbW1lbnQ6...",
      "url": "https://github.com/kremer-regis/simubudget/releases/download/v1.2.0/simubudget_1.2.0_x64-setup.exe"
    }
  }
}
```

### Fichiers `.sig`
Signature cryptographique de chaque binaire. L'application vérifie cette signature avant d'installer quoi que ce soit — si la signature ne correspond pas à la clé publique intégrée, l'installation est refusée.

---

## Configuration de l'updater

```json
// tauri.conf.json
{
  "plugins": {
    "updater": {
      "active": true,
      "endpoints": [
        "https://releases.simubudget.fr/{{target}}/{{arch}}/{{current_version}}"
      ],
      "dialog": true,
      "pubkey": "YOUR_PUBLIC_KEY_HERE"
    }
  }
}
```

---

## Sécurité du système de mise à jour

Le système repose sur une paire de clés asymétriques :

| Clé | Localisation | Usage |
|---|---|---|
| **Clé privée** | Machine du développeur uniquement, **jamais dans le dépôt** | Signe les binaires à chaque release |
| **Clé publique** | Intégrée dans l'application au build | Vérifie la signature avant installation |

**Conséquences si la clé privée est compromise :**
Un attaquant pourrait distribuer une fausse mise à jour que l'application installerait automatiquement. C'est une faille critique. La clé privée ne doit jamais être commitée, partagée ou stockée dans un environnement non sécurisé.

**Conséquences si la clé publique est incorrecte :**
Toutes les mises à jour légitimes seront refusées. L'application restera bloquée sur la version installée.

---

## Targets Windows

Deux formats sont générés automatiquement par `tauri build` :

| Format | Usage recommandé |
|---|---|
| `.msi` | Déploiement en entreprise, GPO, IT |
| `.nsis` (`.exe`) | Distribution grand public, installation guidée |

---

## Scripts de build

```bash
# Développement local
npm run dev

# Build production (génère les deux installers Windows)
npm run build
# ou directement :
tauri build

# Vérification avant release
npm run type-check      # TypeScript sans erreur
npm run test            # Tests React (Vitest)
npm run test:rust       # Tests Rust (cargo test)
npm run lint            # ESLint zéro warning
```

---

## Versioning

Le projet suit [Semantic Versioning](https://semver.org/) :

- `MAJOR.MINOR.PATCH`
- **MAJOR** : changement incompatible (ex: refonte du modèle de données SQLite)
- **MINOR** : nouvelle fonctionnalité rétrocompatible (ex: ajout du module achat)
- **PATCH** : correction de bug ou mise à jour de données de référence

Les tags git déclenchent la release : `git tag v1.2.0 && git push --tags`.
