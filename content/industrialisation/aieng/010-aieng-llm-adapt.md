---
title: Adapter un LLM — Training, Fine-tuning, Grounding
notations: true
---

:::compare
- **Training** : construire un modèle **depuis zéro** sur un dataset massif — très coûteux, réservé aux grands labs
- **Fine-tuning** : repartir d'un modèle pré-entraîné et **l'ajuster** pour le spécialiser (comportement, format, tâche) — moins coûteux ; peu adapté pour injecter des connaissances qui changent souvent, c'est le rôle du grounding
- **Grounding** : connecter le modèle à des données externes **au moment de l'usage** (typiquement via [RAG](#aieng-rag-why)) — pas de ré-entraînement du tout
:::

![Trois façons d’adapter un modèle](../../diagrams/ai-llm-adapt.svg)

**Comment choisir** : s'il manque des **informations** au modèle, lui donner des documents ; s'il a les informations mais
répond mal (ton, format, raisonnement du métier), l'ajuster. Toujours essayer le prompt d'abord.

### LoRA en une formule

```math
W' = W + \frac{\alpha}{r}\, B A
\qquad
B \in \mathbb{R}^{d \times r}, \; A \in \mathbb{R}^{r \times d}
```

$W$ est une matrice de poids gelée, $r$ un petit rang, $\alpha$ un facteur d'échelle. Seules $A$ et $B$ sont apprises.
**Exemple** : pour $d = 4096$ et $r = 8$, on entraîne $2 \times 4096 \times 8 = 65\,536$ nombres au lieu des 16,8 millions
de $W$, soit 0,4 %.

Le **PEFT** (Parameter-Efficient Fine-Tuning) limite le coût du fine-tuning : on **freeze** le modèle pré-entraîné et on n'entraîne qu'une petite partie des paramètres — ex: **LoRA** (Low-Rank Adaptation), deux petites matrices de rang faible ajoutées **en parallèle** de couches existantes, seules entraînées.

> [!TIP]
> Autres variantes de fine-tuning : l'**instruction tuning** (entraîner sur des paires instruction→réponse, pour généraliser à des tâches non vues) et l'**apprentissage par préférences** — **RLHF** (un modèle de récompense appris sur des jugements humains guide ensuite du RL) ou **DPO** (réglage direct sur des paires réponse préférée / rejetée) — sont à la base des modèles "chat" grand public.

> [!TIP]
> **Voir en pratique** : [AmeliorIA ▸ Choisir une méthode](https://tekio.org/amelioria/choisir-une-methode.html) (quelle adaptation selon le besoin) · [AmeliorIA ▸ Fine-tuning supervisé](https://tekio.org/amelioria/fine-tuning-supervise.html) (méthode et exemple) · [AmeliorIA ▸ PEFT](https://tekio.org/amelioria/peft.html) (LoRA et variantes) · [AmeliorIA ▸ Optimisation des préférences](https://tekio.org/amelioria/optimisation-preferences.html) (DPO et variantes) · [MemorIA GCP ▸ Régler Gemini](https://tekio.org/memoria-gcp/regler-gemini.html) (le service géré)
