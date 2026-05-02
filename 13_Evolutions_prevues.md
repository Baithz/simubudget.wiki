# 13 — Évolutions prévues

## Roadmap globale

Le développement de SimuBudget est organisé en phases successives. Chaque phase a un objectif clair et des critères de validation mesurables.

```
Phase 0  (sem 1-2)  : Fondations — moteur de calcul Rust opérationnel
Phase 1  (sem 3-5)  : MVP — budget + location + achat basique
Phase 2  (sem 6-9)  : Intelligence — SSF complet, alertes, scénarios
Phase 3  (sem 10-14): Prédictions + assistant IA + export PDF
Phase 4  (sem 15-18): Finition + build + distribution Windows
Phase 5  (mois 5-8) : Version web + premium + B2B
```

---

## Phase 0 — Fondations (semaines 1-2)

**Objectif :** le moteur de calcul tourne et les tests passent, sans interface.

- [x] Setup projet Tauri 2 + React 18 + TypeScript
- [x] Moteur de calcul budget de base (reste à vivre, taux d'effort)
- [x] Calcul APL approximatif avec données zones
- [x] Calcul Prime d'activité
- [x] SSF basique (3 composantes sur 5)
- [x] Tests unitaires moteur Rust (couverture > 90 %)
- [x] Base de données SQLite + schéma profil

---

## Phase 1 — MVP fonctionnel (semaines 3-5)

**Objectif :** un utilisateur peut simuler location ET achat en moins de 3 minutes chacun.

- [ ] Onboarding guidé (5 étapes, choix de mode dès le début)
- [ ] Dashboard avec SSF + reste à vivre
- [ ] Module simulation location complet (APL, taux d'effort, loyer optimal)
- [ ] Module simulation achat v1 : mensualité, taux d'endettement, frais de notaire, vérification apport
- [ ] Calcul PTZ automatique selon ville + profil
- [ ] Alertes CRITIQUE et DANGER (location + achat)
- [ ] Recommandations simples
- [ ] Sauvegarde/chargement profil
- [ ] Mode sombre

**Critère de validation MVP :**
> Un utilisateur non-technique peut obtenir une réponse claire à "puis-je louer cet appartement ?" ET "puis-je acheter cette maison ?" en moins de 3 minutes chacune.

---

## Phase 2 — Intelligence (semaines 6-9)

- [ ] SSF complet (5 composantes), achat intégré comme cas spécifique
- [ ] Comparaison Achat vs Location — graphe sur 20 ans + point de bascule
- [ ] Scénario "Renégociation de crédit" et "Revente avant terme"
- [ ] Simulateur investissement locatif (rendement brut/net, cash-flow)
- [ ] Module scénarios — 5 scénarios prédéfinis (naissance, séparation, perte d'emploi...)
- [ ] Projection 12 mois
- [ ] Comparateur de villes (20 grandes villes) avec prix m² médian
- [ ] Charges estimées automatiquement (copropriété, taxe foncière, entretien)
- [ ] Import CSV bancaire basique

---

## Phase 3 — Prédictions & Assistant (semaines 10-14)

- [ ] Projection 24 mois avec événements (fin différé PTZ, renégociation...)
- [ ] Tous les scénarios achat (Achat + Travaux, LMNP, investissement locatif)
- [ ] Simulation Éco-PTZ et MaPrimeRénov' selon travaux et DPE
- [ ] Assistant conversationnel (questions achat incluses)
- [ ] Mode "Stress test" (perte d'emploi + hausse taux → impact crédit)
- [ ] Export rapport PDF (version locataire + version acheteur)
- [ ] Comparateur de villes étendu (50 villes, prix m² par quartier)

---

## Phase 4 — Finition & Distribution (semaines 15-18)

- [ ] Import CSV tous formats bancaires majeurs (BNP, CA, LCL, Boursorama, SG)
- [ ] Détection de dépenses inutiles + alerte découvert imminent
- [ ] Système de mise à jour des données de référence (taux PTZ, barèmes notaire...)
- [ ] Onboarding amélioré avec tour guidé
- [ ] Accessibilité WCAG AA
- [ ] Installateur Windows (NSIS + MSI)
- [ ] Auto-update via Tauri Updater
- [ ] Landing page produit

---

## Phase 5 — Premium & Web (mois 5-8)

- [ ] Version web (React + Supabase)
- [ ] Compte utilisateur optionnel + synchronisation multi-appareils
- [ ] Fonctionnalités premium (historique, export avancé, projections illimitées)
- [ ] API partenaires (Action Logement, courtiers, agences immobilières)
- [ ] Widget "Simuler avant de visiter" intégrable sur sites d'annonces
- [ ] Mode conseiller (accompagnement tiers, partage de simulation)

---

## Fonctionnalités spécifiques en cours d'étude

### Optimisation carburant
Intégration d'un module de suivi du coût kilométrique réel (carburant + entretien + assurance), pour comparer véhicule personnel vs transports en commun vs covoiturage sur un trajet donné.

### Optimisation courses alimentaires
Suivi du coût moyen par foyer et comparaison avec les indices INSEE. Alertes si le budget alimentation dérive significativement.

### IA budgétaire proactive
Notifications hebdomadaires automatiques sans que l'utilisateur n'ait à ouvrir l'application : "Tu as dépensé 340 € en loisirs ce mois-ci, soit 190 € de plus que prévu. Tu veux ajuster ?"

### Comparaison multi-profils (couple)
Mode partagé où chaque membre du foyer voit sa propre situation ET la situation consolidée du couple, avec répartition configurable des charges communes.

---

## Calendrier de mise à jour des données de référence

Certaines données embarquées changent chaque année et doivent être mises à jour avant la release annuelle :

| Donnée | Source officielle | Fréquence |
|---|---|---|
| Barèmes APL | Legifrance / CAF | Annuel (janvier) |
| Zones et plafonds PTZ | service-public.fr | En cas de réforme |
| Frais de notaire (droits de mutation) | Notaires de France | Annuel |
| Taux crédit de référence | Empruntis / Meilleurtaux | Trimestriel |
| Coûts alimentaires INSEE | insee.fr | Annuel |
| Prix m² médians par ville | DVF / Meilleurs Agents | Annuel |
| SMIC et plafonds Sécu | legifrance.gouv.fr | Annuel (janvier) |
