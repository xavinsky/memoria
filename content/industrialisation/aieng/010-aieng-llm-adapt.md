---
title: Adapter un LLM — Training, Fine-tuning, Grounding
---

:::compare
- **Training** : construire un modèle **depuis zéro** sur un dataset massif — très coûteux, réservé aux grands labs
- **Fine-tuning** : repartir d'un modèle pré-entraîné et **l'ajuster** pour le spécialiser (comportement, format, tâche) — moins coûteux ; peu adapté pour injecter des connaissances qui changent souvent, c'est le rôle du grounding
- **Grounding** : connecter le modèle à des données externes **au moment de l'usage** (typiquement via [RAG](#aieng-rag-why)) — pas de ré-entraînement du tout
:::

Le **PEFT** (Parameter-Efficient Fine-Tuning) limite le coût du fine-tuning : on **freeze** le modèle pré-entraîné et on n'entraîne qu'une petite partie des paramètres — ex: **LoRA** (Low-Rank Adaptation), deux petites matrices de rang faible ajoutées **en parallèle** de couches existantes, seules entraînées.

> [!TIP]
> 💡 Autres variantes de fine-tuning : l'**instruction tuning** (entraîner sur des paires instruction→réponse, pour généraliser à des tâches non vues) et l'**apprentissage par préférences** — **RLHF** (un modèle de récompense appris sur des jugements humains guide ensuite du RL) ou **DPO** (réglage direct sur des paires réponse préférée / rejetée) — sont à la base des modèles "chat" grand public.

> [!TIP]
> 🔗 **Voir en pratique** : [AmeliorIA ▸ Choisir une méthode](https://tekio.org/amelioria/choisir-une-methode.html) (quelle adaptation selon le besoin) · [AmeliorIA ▸ Fine-tuning supervisé](https://tekio.org/amelioria/fine-tuning-supervise.html) (méthode et exemple) · [AmeliorIA ▸ PEFT](https://tekio.org/amelioria/peft.html) (LoRA et variantes) · [AmeliorIA ▸ Optimisation des préférences](https://tekio.org/amelioria/optimisation-preferences.html) (DPO et variantes) · [MemorIA GCP ▸ Régler Gemini](https://tekio.org/memoria-gcp/regler-gemini.html) (le service géré)
