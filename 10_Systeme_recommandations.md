# 10 — Système de recommandations

## Le principe

SimuBudget ne se contente pas d'afficher des chiffres. Il analyse la situation de l'utilisateur et produit des **alertes** et des **recommandations** concrètes. L'objectif est d'être proactif : signaler un problème avant qu'il survienne, et proposer une action précise — pas un conseil vague.

Chaque alerte a un niveau de sévérité, un message clair, et quand c'est possible, une suggestion chiffrée.

---

## Les niveaux d'alerte

| Niveau | Couleur | Quand l'utiliser |
|---|---|---|
| **CRITIQUE** 🔴 | Rouge foncé (#991b1b) | Situation financière insoutenable, action immédiate nécessaire |
| **DANGER** 🔴 | Rouge (#ef4444) | Seuil réglementaire dépassé ou situation très fragile |
| **VIGILANCE** 🟠 | Orange | Tendance préoccupante, zone de risque |
| **INFO** 🔵 | Bleu | Opportunité manquée (aide non perçue, optimisation possible) |
| **CONSEIL** 🟢 | Vert | Situation saine, pistes d'amélioration supplémentaires |

---

## Catalogue complet des alertes

### Niveau CRITIQUE

```
Reste à vivre < 0
→ "Votre budget est déficitaire de {X}€ ce mois-ci."

Taux d'endettement > 50 %
→ "Votre taux d'endettement est de {X}% — bien au-delà de tout plafond bancaire."

Apport insuffisant pour couvrir les frais de notaire (achat)
→ "Votre apport de {X}€ est inférieur aux frais de notaire estimés ({Y}€).
   Aucune banque n'acceptera ce dossier en l'état."

Taux d'endettement post-achat > 45 %
→ "Avec ce crédit, votre taux d'endettement atteindrait {X}% — un refus bancaire est quasi-certain."

Projection : rupture financière dans moins de 2 mois
→ "À ce rythme, votre budget sera négatif dans {N} mois."
```

### Niveau DANGER

```
Reste à vivre < 200€
→ "Il vous reste {X}€ après toutes vos charges. Le moindre imprévu peut tout déséquilibrer."

Taux d'effort logement > 40 %
→ "Vous consacrez {X}% de vos revenus au logement — au-delà du seuil de vigilance bancaire."

Taux d'endettement post-achat entre 35 % et 45 % (dépasse HCSF)
→ "Votre taux d'endettement post-achat serait de {X}% — au-dessus du plafond HCSF de 35%.
   La plupart des banques refuseront ce dossier."

Épargne résiduelle après apport < 1 mois de charges
→ "Après votre apport, il ne vous resterait que {X}€ d'épargne — aucun coussin en cas de travaux urgents."
```

### Niveau VIGILANCE

```
Taux d'effort logement entre 33 % et 40 %
→ "Votre loyer représente {X}% de vos revenus. La limite généralement admise est 33 %."

Épargne < 1 mois de charges
→ "Votre épargne couvre moins d'un mois de dépenses fixes. Objectif minimum : 3 mois."

Apport < 10 % du prix d'achat
→ "Votre apport représente {X}% du prix. En dessous de 10 %, certaines banques refusent d'emblée."

DPE F ou G sur le bien ciblé
→ "Ce bien est classé DPE {G}. Il sera interdit à la location dès {année} et difficile à revendre."

Revenus variables sans matelas de sécurité
→ "Vos revenus sont variables mais votre épargne ne couvre que {N} jours de charges fixes."
```

### Niveau INFO

```
APL potentielle non simulée
→ "Selon votre profil, vous pourriez être éligible à l'APL. Simulez votre logement pour le vérifier."

PTZ disponible non encore utilisé dans la simulation
→ "Vous êtes probablement éligible au PTZ. Ajoutez votre ville pour le calculer automatiquement."

Loyer supérieur au médian local
→ "Ce loyer est {X}% au-dessus du loyer médian de {ville}. Une négociation est peut-être possible."

Assurance emprunteur supérieure au marché
→ "Votre assurance à {X}% semble élevée pour votre profil. Une délégation pourrait économiser {Y}€/mois."
```

### Niveau CONSEIL

```
SSF > 75 — pistes d'amélioration
→ "Votre situation est solide ({X}/100). Pour aller plus loin : {piste_1}, {piste_2}."

Renégociation de crédit possible
→ "Votre crédit est à {X}%, le marché est à {Y}%. Renégocier pourrait vous économiser {Z}€ au total."

Budget équilibré avec marge d'épargne
→ "Vous pourriez épargner {X}€/mois de plus en réduisant légèrement votre enveloppe {catégorie}."
```

---

## Logique de priorisation

Quand plusieurs alertes sont actives simultanément, elles sont triées selon cette priorité :

1. **Sécurité immédiate** — traiter CRITIQUE et DANGER avant tout
2. **Stabilisation** — identifier la variable qui fait le plus bouger le SSF et proposer l'action avec le meilleur ratio effort/impact
3. **Optimisation** — maximiser les aides non perçues, identifier les charges compressibles
4. **Projection** — anticiper les événements à risque identifiables

L'interface n'affiche jamais plus de 5 alertes à la fois pour éviter la surcharge cognitive. Les alertes de niveau inférieur sont accessibles via un "voir tout".

---

## Moteur de règles (implémentation Rust)

Le moteur d'alertes est implémenté dans `src-tauri/src/calculator/rules.rs`. Chaque règle est une fonction qui reçoit le `SimulationResult` et retourne une `Option<Alert>`.

```rust
// calculator/rules.rs

pub fn rule_critical_negative_balance(result: &BudgetResult) -> Option<Alert> {
    if result.real_disposable_income < 0 {
        Some(Alert {
            level: AlertLevel::Critical,
            code: "NEGATIVE_BALANCE",
            message: format!(
                "Votre budget est déficitaire de {}€ ce mois-ci.",
                format_euros(-result.real_disposable_income)
            ),
            suggestion: Some("Identifiez les charges compressibles ou augmentez vos revenus.".into()),
        })
    } else {
        None
    }
}

pub fn rule_hcsf_exceeded(debt_ratio: f64) -> Option<Alert> {
    if debt_ratio > 0.35 {
        Some(Alert {
            level: if debt_ratio > 0.45 { AlertLevel::Critical } else { AlertLevel::Danger },
            code: "HCSF_EXCEEDED",
            message: format!(
                "Votre taux d'endettement post-achat serait de {:.1}% — au-dessus du plafond HCSF de 35%.",
                debt_ratio * 100.0
            ),
            suggestion: Some(format!(
                "Allonger la durée à {} ans ramènerait votre taux sous 35%.",
                optimal_duration(debt_ratio)
            )),
        })
    } else {
        None
    }
}
```

---

## Recommandations vs alertes

La distinction est importante :

- Une **alerte** signale un problème ou une opportunité. Elle est passive — elle informe.
- Une **recommandation** propose une action précise avec un impact estimé. Elle est active — elle guide.

Exemple :

> **Alerte DANGER** : "Votre taux d'endettement serait de 38 %"
>
> **Recommandation** : "En allongeant la durée de 3 ans (20 → 23 ans), votre taux passerait à 34,2 % et votre mensualité baisserait de 87 €/mois — au prix de 8 400 € d'intérêts supplémentaires sur la durée totale."

La recommandation donne à l'utilisateur les informations nécessaires pour décider. Elle ne décide pas à sa place.
