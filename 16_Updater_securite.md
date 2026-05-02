# 16 — Updater et sécurité

## Vue d'ensemble

Le système de mise à jour automatique est l'une des surfaces d'attaque les plus critiques d'une application desktop. Une mise à jour compromise pourrait installer du code malveillant sur la machine de l'utilisateur. SimuBudget utilise le système de signature cryptographique intégré à Tauri pour garantir l'authenticité de chaque mise à jour.

---

## Fonctionnement du système de signature

Le mécanisme repose sur une cryptographie asymétrique (ed25519) :

```
PRODUCTION                              CLIENT
─────────────────                       ──────────────────────────
Développeur génère la release           Application contient :
    │                                     └── clé PUBLIQUE (intégrée au build)
    ▼
Binaire + signature (clé PRIVÉE)        Au démarrage :
    │                                     └── télécharge latest.json
    ▼                                     └── télécharge binaire + .sig
GitHub Releases :                         └── vérifie .sig avec clé PUBLIQUE
  ├── simubudget_1.x.x_x64-setup.exe         │
  ├── simubudget_1.x.x_x64-setup.exe.sig     ├── OK → installation
  └── latest.json                            └── KO → refus, alerte utilisateur
```

---

## Génération des clés (une seule fois)

```bash
# Générer la paire de clés (à faire une seule fois, conserver précieusement)
tauri signer generate -w ~/.tauri/simubudget.key

# Sortie :
# Clé privée : ~/.tauri/simubudget.key
# Clé publique : affichée dans le terminal → à copier dans tauri.conf.json
```

La clé publique s'intègre dans la configuration :

```json
// tauri.conf.json
{
  "plugins": {
    "updater": {
      "pubkey": "dW50cnVzdGVkIGNvbW1lbnQ6..."
    }
  }
}
```

---

## Signature lors d'une release

```bash
# Build production
npm run build

# Signer les binaires générés
tauri signer sign \
  -k ~/.tauri/simubudget.key \
  src-tauri/target/release/bundle/nsis/simubudget_1.x.x_x64-setup.exe

# Résultat : création du fichier .sig correspondant
```

---

## Risques et contre-mesures

### Clé privée exposée

**Scénario :** la clé privée est commitée par erreur dans le dépôt git, ou stockée sur un serveur compromis.

**Conséquence :** un attaquant peut signer n'importe quel binaire que l'application installera automatiquement sans résistance.

**Contre-mesures :**
- La clé privée ne quitte jamais la machine du développeur
- Elle n'est jamais dans le dépôt git (`.gitignore` explicite)
- Elle n'est jamais dans les variables d'environnement CI/CD accessibles aux logs
- En cas de compromission suspectée : générer une nouvelle paire de clés + publier une mise à jour d'urgence qui met à jour la clé publique intégrée

### Clé publique incorrecte dans l'application

**Scénario :** une erreur de copier-coller intègre une mauvaise clé publique dans le build.

**Conséquence :** toutes les mises à jour seront refusées. Les utilisateurs restent bloqués sur la version actuelle.

**Contre-mesures :**
- Toujours tester le système d'update sur un environnement de staging avant chaque release
- Vérifier dans les logs Tauri que la signature est acceptée

### Serveur de releases compromis

**Scénario :** le compte GitHub est compromis et un attaquant remplace les fichiers de release.

**Conséquence :** l'attaquant ne peut pas signer les binaires (il n'a pas la clé privée). La vérification de signature côté client bloque l'installation.

**Contre-mesures :**
- Activer la double authentification sur le compte GitHub
- Le système de signature est le dernier rempart même si le serveur est compromis

---

## Checklist sécurité avant chaque release

```
□ La clé privée n'est pas dans le dépôt git
□ Le fichier latest.json pointe vers la bonne version
□ Les deux binaires (.msi et .nsis) ont bien un fichier .sig correspondant
□ Le test d'update a été réalisé sur une machine vierge
□ La signature a été vérifiée manuellement sur le binaire principal
□ Les notes de release (changelog) sont rédigées
□ Le tag git correspond à la version dans tauri.conf.json
```

---

## Sécurité générale de l'application

Au-delà du système de mise à jour, SimuBudget applique plusieurs principes de sécurité :

### Content Security Policy (CSP)

```json
{
  "app": {
    "security": {
      "csp": "default-src 'self'; connect-src 'self' https://api.anthropic.com"
    }
  }
}
```

Les connexions réseau sont **uniquement** autorisées vers `api.anthropic.com` (assistant IA). Tout autre appel réseau est bloqué par la CSP.

### Permissions Tauri minimales

L'application ne demande que les permissions dont elle a réellement besoin :

- `fs` : lecture/écriture dans `$APPDATA/simubudget/` et `$DOWNLOAD/` uniquement
- `dialog` : ouverture de dialogues de fichier (import CSV, export PDF)
- `updater` : vérification et installation des mises à jour

### Données locales uniquement

Toutes les données financières de l'utilisateur restent sur sa machine. Il n'y a pas de serveur, pas de compte, pas de synchronisation réseau par défaut. La seule exception possible est la synchronisation optionnelle multi-appareils prévue en Phase 5, qui sera opt-in et chiffrée.

### Pas de `unsafe` Rust

Le backend Rust est entièrement écrit sans bloc `unsafe`. Toutes les erreurs sont gérées via `Result<T, SimuError>`. Les accès mémoire potentiellement dangereux sont impossibles par construction.
