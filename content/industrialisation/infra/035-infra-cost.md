---
title: Coût d'un projet IA
subgroup: Matériel
notations: true
---

Trois postes : **construire** (données, entraînement ou réglage), **servir** (inférence), **tenir en vie** (évaluation, surveillance, reprises). Le deuxième croît avec l'usage, le troisième se paie surtout en temps humain.

## Modèle appelé par API

```math
\text{coût mensuel} = N \times (t_{e} \times p_{e} + t_{s} \times p_{s})
```

$N$ requêtes par mois, $t_e$ et $t_s$ tokens d'entrée et de sortie par requête, $p_e$ et $p_s$ prix par token. La sortie est plus chère que l'entrée ; l'entrée est souvent la plus volumineuse (consignes, documents, historique).

Exemple avec des prix **fictifs** de 1 USD et 5 USD par million de tokens, pour 100 000 requêtes de 6 000 tokens en entrée et 500 en sortie : 600 USD d'entrée + 250 USD de sortie = **850 USD par mois**.

## Modèle hébergé soi-même

On paie le GPU **qu'il travaille ou non** : prix horaire × heures allumées (ou achat amorti + électricité), plus l'exploitation. Avec un GPU **fictif** à 2 USD de l'heure, allumé en continu : 1 460 USD par mois.

:::compare
- **VRAM** : poids + KV-cache de toutes les requêtes simultanées ([Configuration hardware](#infra-hardware-gpu)) ; elle fixe le GPU minimal
- **Débit** : tokens par seconde **au pic**, pas en moyenne (50 millions de tokens de sortie par mois font 19 tokens/s en moyenne seulement) ; il fixe le nombre de GPU ([Servir un modèle](#mlops-model-serving))
:::

![Point d’équilibre](../../diagrams/infra-cost-breakeven.svg)

### Où est l'équilibre

Avec les prix fictifs ci-dessus, une requête par API coûte 0,0085 USD. Le GPU à 1 460 USD par mois devient moins cher à
partir de :

```math
N^* = \frac{\text{coût fixe}}{\text{coût par requête}} = \frac{1460}{0{,}0085} \approx 172\,000
```

Sous réserve que ce GPU **tienne le débit** au pic et que le modèle auto-hébergé passe la même évaluation. Ajouter le
temps d'exploitation, souvent le poste oublié.

## Entraînement et réglage

- Sur ses GPU : nombre de GPU × heures × prix horaire, **multiplié par le nombre d'essais**
- Réglage facturé par un fournisseur : tokens du jeu × *epochs* × prix par token d'entraînement

## Leviers, du moins cher au plus lourd

1. Raccourcir le contexte (moins de passages, historique résumé) et borner la sortie
2. Cache : réponses déjà connues, préfixe commun du prompt
3. Traitement par lots quand la réponse peut attendre
4. Un modèle plus petit, tant que l'évaluation passe ([Choisir un LLM](#aieng-llm-choice))
5. [Quantization](#mlops-model-compression) et [optimisation de l'inférence](#mlops-inference-optimization) (auto-hébergé)

> [!WARNING]
> Un [agent](#aieng-agents) appelle le modèle plusieurs fois par demande, avec un historique qui grossit : chiffrer à partir de traces réelles, pas d'un appel unique.

> [!TIP]
> **Voir en pratique** : [MemorIA GCP ▸ Application de référence](https://tekio.org/memoria-gcp/reference-application.html) (le même calcul avec des tarifs réels).
