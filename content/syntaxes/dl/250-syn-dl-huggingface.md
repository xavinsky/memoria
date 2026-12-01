---
title: Hugging Face — pipeline pré-entraîné
subgroup: LLM
subsubgroup: Transformers
type: syntax
---

## Charger un pipeline pré-entraîné
Syntaxe:
```
from transformers import pipeline
pipe = **pipeline**("sentiment-analysis", model="nlptown/bert-base-multilingual-uncased-sentiment")
```
Résultat: combine automatiquement le tokenizer **et** le modèle adaptés à la tâche et au modèle choisis

## Exécuter le pipeline
Syntaxe:
```
result = pipe("Ce film est excellent")
result[0]['label']
```
Résultat: sortie déjà post-traitée (ici '5 stars'), pas des tokens ni des logits

## Sans préciser de modèle (défaut HuggingFace)
Syntaxe:
```
pipe = pipeline("sentiment-analysis")
pipe("Transformers are awesome!")
```
Résultat: pratique pour prototyper ; le modèle par défaut est **anglais**, peu fiable sur du français — préciser model=

## Générer du texte (traduction, résumé, question-réponse)
Incorrect: pipeline("translation") / pipeline("summarization") / pipeline("question-answering")
Syntaxe:
```
pipe = pipeline("**text-generation**", model="HuggingFaceTB/SmolLM2-135M-Instruct")
pipe([{"role": "user", "content": consigne}], max_new_tokens=200)
```
Résultat: ces trois tâches sont retirées de transformers 5 : on les demande en consigne à un modèle instruct (SmolLM2-135M sert à essayer l'appel, pas à obtenir un bon résultat)

## Autres tâches courantes (même interface)
Syntaxe:
```
pipeline("zero-shot-classification", model="MoritzLaurer/mDeBERTa-v3-base-mnli-xnli")(texte, candidate_labels=["livraison", "facturation"])
pipeline("fill-mask", model="almanach/camembert-base")("Paris est la <mask> de la France.")
pipeline("automatic-speech-recognition", model="openai/whisper-tiny")("audio.wav")
```
Résultat: même abstraction pipeline(tâche, model=...) — seuls le nom de la tâche et les arguments d'appel changent
