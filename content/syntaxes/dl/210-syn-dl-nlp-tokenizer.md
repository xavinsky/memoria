---
title: TextVectorization — mots vers entiers
subgroup: LLM
subsubgroup: NLP
type: syntax
---

## Construire le vocabulaire (mots → entiers)
Incorrect: from tensorflow.keras.preprocessing.text import Tokenizer
Syntaxe:
```
from keras.layers import TextVectorization
vec = **TextVectorization**(output_mode='int', output_sequence_length=200)
vec.**adapt**(X)
```
Résultat: équivalent d'un .fit() Sklearn — construit le vocabulaire à partir du corpus, après passage en minuscules et retrait de la ponctuation (Tokenizer est déprécié et absent du paquet keras)

## Convertir les phrases en séquences d'entiers
Syntaxe: X_token = **vec**(X)
Résultat: équivalent d'un .transform() — un entier par mot, complété par des 0 à la **fin** jusqu'à output_sequence_length

## Consulter le vocabulaire
Syntaxe: vec.**get_vocabulary**()
Résultat: l'indice d'un mot est son entier ; 0 = '' (padding), 1 = '[UNK]' (mot inconnu)

## Plafonner la longueur (accélère l'entraînement)
Syntaxe: TextVectorization(**output_sequence_length**=200)
Résultat: tronque les phrases plus longues et complète les plus courtes ; sans ce paramètre, la longueur est celle de la plus longue phrase du batch — souvent démesurée à cause de quelques outliers

## Intégrer la tokenisation au modèle
Syntaxe:
```
model = keras.Sequential([
    keras.Input(shape=(), dtype="string"),
    **vec**,
    layers.Embedding(input_dim=vec.vocabulary_size(), output_dim=50, mask_zero=True),
])
```
Résultat: le modèle prend du texte brut et la vectorisation est sauvegardée avec lui ; à .fit(), passer les textes en tf.constant(X) (un tableau NumPy de chaînes est refusé)
