---
title: AI Act & RGPD — ce qui s'applique à un projet d'IA
---

Deux règlements européens se cumulent : l'**AI Act** (règlement 2024/1689) encadre les systèmes d'IA selon leur risque, le **RGPD** (règlement 2016/679) encadre les données personnelles, avec ou sans IA. Repères à confronter aux textes ; ce n'est pas un avis juridique.

![Les niveaux de risque](../../diagrams/sec-ai-act.svg)

### Situer un projet

1. Est-ce un **système d'IA**, et quel est votre rôle : fournisseur (vous le mettez sur le marché) ou déployeur (vous
   l'utilisez) ? Les obligations diffèrent.
2. L'usage figure-t-il dans les **pratiques interdites** ?
3. Relève-t-il du **haut risque** (annexes I et III) ?
4. Parle-t-il à des personnes ou génère-t-il des contenus (**transparence**) ?
5. Traite-t-il des **données personnelles** ? Alors le RGPD s'ajoute, quel que soit le niveau.

| Niveau (AI Act) | Exemples | Conséquence |
|---|---|---|
| **Pratiques interdites** (art. 5) | manipulation causant un préjudice, notation sociale, deepfakes sexuels sans consentement | interdiction |
| **Haut risque** (annexes I et III) | emploi, éducation, crédit et services essentiels, biométrie, justice ; composants de produits réglementés | gestion des risques, qualité des données, documentation, journalisation, contrôle humain |
| **Transparence** (art. 50) | chatbot, contenu généré ou deepfake | dire qu'on parle à une IA, marquer les contenus générés |
| **Autres usages** | filtre anti-spam, recommandation de produits | pas d'obligation propre au niveau de risque |

Les **modèles à usage général** (LLM) ont leurs propres obligations pour leur fournisseur : documentation technique, information des intégrateurs, politique de respect du droit d'auteur, résumé des données d'entraînement ; plus pour les modèles à risque systémique. Un modèle publié sous licence libre et ouverte, poids compris, est dispensé de la documentation technique et de l'information des intégrateurs, sauf s'il présente un risque systémique (art. 53). Intégrer un LLM dans une application ne fait en général pas de vous son fournisseur ; le modifier peut le faire, quand le calcul de la modification dépasse le tiers de celui de l'entraînement d'origine selon les [lignes directrices de la Commission](https://digital-strategy.ec.europa.eu/en/faqs/guidelines-obligations-general-purpose-ai-providers) (non contraignantes). Dans tous les cas, votre système garde son propre niveau de risque.

| À partir du | S'applique |
|---|---|
| 2 février 2025 | pratiques interdites, maîtrise de l'IA par le personnel (art. 4) |
| 2 août 2025 | modèles à usage général, sanctions |
| 2 août 2026 | application générale, dont la transparence (art. 50) |
| 2 décembre 2026 | interdiction des deepfakes sexuels et des contenus pédocriminels générés ; marquage des contenus pour les systèmes génératifs mis sur le marché avant le 2 août 2026 |
| 2 décembre 2027 | haut risque de l'annexe III |
| 2 août 2028 | haut risque des produits réglementés (annexe I) |

> [!WARNING]
> **Sanctions maximales** : 35 M€ ou 7 % du chiffre d'affaires mondial pour une pratique interdite, 15 M€ ou 3 % pour les autres obligations principales.

**RGPD** — dès qu'une donnée personnelle entre dans un jeu d'entraînement, un prompt, une trace ou un index :

:::compare
- **Finalité et base légale** : un usage défini et licite, y compris pour réutiliser des données existantes à l'entraînement
- **Minimisation et durée** : masquer avant d'envoyer au modèle (cf. [Guardrails](#aisec-llm-guardrails)), limiter ce que les traces gardent et combien de temps
- **Droits des personnes** : accès, rectification, effacement — simples sur un index RAG (supprimer les passages), difficiles sur un modèle entraîné
- **Décision automatisée (art. 22)** : pas de décision à effet juridique ou similaire prise par la seule machine, hors exceptions encadrées
- **Sous-traitant et transferts** : contrat avec le fournisseur du modèle, et savoir où les données sont traitées
- **Analyse d'impact (AIPD)** : requise quand le traitement présente un risque élevé pour les personnes
:::

> [!TIP]
> Textes : [AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj), [modification de juillet 2026](https://eur-lex.europa.eu/eli/reg/2026/1744/oj) (qui reporte le haut risque), [RGPD](https://eur-lex.europa.eu/eli/reg/2016/679/oj) ; guide pratique : [CNIL, fiches IA](https://www.cnil.fr/fr/les-fiches-pratiques-ia). Dates vérifiées au 30 novembre 2026.

> [!TIP]
> **Voir en pratique** : [ExemplIA ▸ Garde](https://tekio.org/exemplia/garde.html) (masquage des données personnelles) · [ExemplIA ▸ Conformité de l'application](https://tekio.org/exemplia/conformite-application.html) (ce qui est fait et ce qui manque) · [AmeliorIA ▸ Désapprentissage](https://tekio.org/amelioria/desapprentissage.html) (retirer une connaissance d'un modèle)
