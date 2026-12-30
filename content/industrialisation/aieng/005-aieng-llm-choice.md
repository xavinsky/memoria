---
title: Choisir un LLM
notations: true
---

Il n'y a pas de meilleur modèle en général : il y a le **plus petit modèle qui passe l'évaluation** de la tâche, dans les contraintes du projet.

![Trois filtres](../../diagrams/ai-llm-choose.svg)

| Critère | La question à se poser |
|---|---|
| **API ou poids ouverts** | Les données peuvent-elles sortir ? A-t-on les moyens d'exploiter des GPU ? |
| **Licence** | L'usage prévu est-il autorisé ? ([Model cards & licences](#aisec-model-cards-licences)) |
| **Langue** | Le modèle tient-il en français, sur le vocabulaire du métier ? |
| **Contexte** | Combien de tokens en entrée et en sortie par requête ? |
| **Capacités** | Images, audio, [appel de fonctions](#aieng-tool-calling), sortie structurée ? |
| **Latence et débit** | Réponse interactive ou traitement par lots ? |
| **Coût** | Au volume prévu, pas au prix unitaire ([Coût d'un projet IA](#infra-cost)) |
| **Taille** (poids ouverts) | Tient-il en VRAM, au besoin [quantifié](#mlops-model-compression) ? |
| **Durée de vie** (API) | Quand le modèle sera-t-il retiré, avec quel préavis ? |
| **Conformité** | Hébergement, conservation des requêtes, réutilisation pour l'entraînement ([AI Act & RGPD](#aisec-ai-act-rgpd)) |

::::derivation {start=1}

:::step Éliminer

Les contraintes non négociables (données, licence, langue, budget) réduisent la liste à quelques candidats.

:::

:::step Constituer un jeu d'évaluation

Des exemples réels de la tâche avec le résultat attendu, cas difficiles et cas sans réponse compris ([Évaluer un LLM ou un agent](#aieng-llm-evaluation-agents)).

:::

:::step Comparer

Mêmes entrées, mêmes métriques, pour chaque candidat : qualité, latence, coût par requête.

:::

:::step Garder le choix réversible

Nom du modèle en configuration, jeu d'évaluation rejoué à chaque changement de modèle ou de prompt.

:::

::::

### Estimer le coût avant de choisir

Les fournisseurs facturent au **token** (un morceau de mot), l'entrée et la sortie à des prix différents :

```math
\text{coût mensuel} = N \times (t_{in}\, p_{in} + t_{out}\, p_{out})
```

$N$ requêtes par mois, $t$ tokens par requête, $p$ prix par token. **Exemple à prix fictifs** : 300 000 requêtes, 1 500
tokens en entrée à 1 € le million, 300 en sortie à 5 € le million. Une requête coûte 0,003 €, le mois 900 €. Ici la
sortie pèse autant que l'entrée, avec cinq fois moins de tokens.

> [!WARNING]
> Un classement public mesure des tâches qui ne sont pas les vôtres : il sert à dresser la liste des candidats, pas à choisir.

> [!TIP]
> **Voir en pratique** : [MemorIA GCP ▸ Choisir un modèle](https://tekio.org/memoria-gcp/choisir-un-modele.html) (la famille Gemini) · [ExemplIA ▸ Installation](https://tekio.org/exemplia/installation.html) (un choix de modèles locaux sur 12 Go de VRAM)
