---
title: Hugging Face — charger tokenizer/modèle séparément & fine-tuner
subgroup: LLM
subsubgroup: Transformers
type: syntax
---

## Charger le tokenizer d'un modèle précis
Syntaxe:
```
from transformers import AutoTokenizer
nom = "distilbert/distilbert-base-uncased"
tokenizer = AutoTokenizer.**from_pretrained**(nom)
```
Résultat: le tokenizer **doit** correspondre exactement au modèle choisi (même vocabulaire) — sinon les tokens ne veulent plus rien dire pour lui

## Tokeniser un batch de textes
Syntaxe:
```
tokens = tokenizer(
    df['text'].tolist(),
    max_length=500, truncation=True, padding=True,
    return_tensors='**pt**',
)
```
Résultat: renvoie un dict de torch.Tensor (input_ids, attention_mask...) ; padding=True aligne sur la plus longue phrase du batch

## Charger le modèle pré-entraîné et récupérer les embeddings
Incorrect: from transformers import TFAutoModel
Syntaxe:
```
import torch
from transformers import AutoModel
model = AutoModel.**from_pretrained**(nom)
model.eval()
with torch.**no_grad**():
    output = model(**tokens)
cls_embedding = output.last_hidden_state[:, 0, :]
```
Résultat: transformers 5 ne gère plus TensorFlow. last_hidden_state a pour shape (n_phrases, n_tokens, hidden_size) ; le token [CLS] (index 0) résume la phrase — utilisable comme feature pour un petit classifieur séparé (BERT gelé)

## Préparer le fine-tuning pour une classification
Syntaxe:
```
from torch.utils.data import DataLoader
from transformers import AutoModelForSequenceClassification
model = AutoModelForSequenceClassification.from_pretrained(nom, **num_labels**=2)
optimizer = torch.optim.**AdamW**(model.parameters(), lr=3e-5)
lignes = [{**{k: v[i] for k, v in tokens.items()}, "labels": torch.tensor(y[i])} for i in range(len(y))]
loader = DataLoader(lignes, batch_size=16, shuffle=True)
```
Résultat: ajoute une tête de classification neuve ; learning rate de 2e-5 à 5e-5 — le défaut d'un Adam (1e-3) détruit les poids pré-entraînés

## Fine-tuner le modèle en entier
Syntaxe:
```
model.train()
for epoch in range(3):
    for batch in loader:
        loss = model(**batch).loss
        loss.**backward**()
        optimizer.**step**()
        optimizer.zero_grad()
```
Résultat: **réentraîne** tous les poids (contrairement à l'extraction de features) ; la loss est calculée par le modèle quand le batch contient labels ; peu d'epochs (2 à 4)
