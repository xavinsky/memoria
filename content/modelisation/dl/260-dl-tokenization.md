---
title: Tokenization — du texte aux entiers
subgroup: LLM
subsubgroup: NLP
---

[[P:TextVectorization]] · [[P:AutoTokenizer]]

Avant même de choisir **comment** représenter un mot (cf. [Embedding](#dl-nlp-word-representation)), il faut d'abord le transformer en **nombre** — un réseau ne lit que ça. La **Tokenization** découpe le texte en **tokens** et remplace chacun par son entier dans un **vocabulaire**. La version la plus simple prend un token par mot :

1. **Construire le vocabulaire** : parcourir le corpus, attribuer un entier à chaque mot rencontré (souvent trié par fréquence décroissante) — un token spécial (ex: `<OOV>`) reçoit tout mot **absent** du vocabulaire au moment de l'usage
2. **Convertir** chaque phrase en séquence de ces entiers
3. **Uniformiser la longueur** (padding) : les phrases n'ont pas toutes le même nombre de mots, or un batch doit être un tableau rectangulaire — compléter les séquences courtes avec un token `<PAD>` (cf. [Séquences de longueurs différentes](#dl-rnn-padding))

**Sous-mots** (BPE, WordPiece, SentencePiece) — ce qu'utilisent BERT et les LLM : un mot fréquent reste entier, un mot rare est découpé en morceaux. Ainsi il n'y a presque plus de mot hors vocabulaire. Exemple avec le tokenizer de CamemBERT (`▁` marque un début de mot) :

```
Les chats dorment paisiblement.  →  ▁Les ▁chats ▁dorment ▁paisible ment .
anticonstitutionnellement        →  ▁anti c onstitutionnelle ment
```

Un token n'est donc pas un mot : une phrase compte en général plus de tokens que de mots, et c'est en tokens que se mesurent le contexte et le coût d'un LLM.

![Fusions de sous-mots](../../diagrams/dl-bpe.svg)

### Comment les sous-mots sont appris (BPE)

1. Découper chaque mot en caractères, avec un signe de fin `_`.
2. Compter les paires voisines dans le corpus.
3. Fusionner la paire la plus fréquente en un nouveau symbole.
4. Recommencer jusqu'à la taille de vocabulaire voulue.

Corpus : « lent » 4 fois, « lente » 3 fois, « vent » 2 fois.

| Fusion | Occurrences | « lente » devient |
|---|---|---|
| e + n → en | 9 | l, en, t, e, _ |
| en + t → ent | 9 | l, ent, e, _ |
| l + ent → lent | 7 | lent, e, _ |
| lent + _ → lent_ | 4 | inchangé |

Le symbole `ent` sert aussi à « vent » : les morceaux fréquents sont partagés.

:::compare
- **Vocabulaire construit sur son propre corpus** : TextVectorization (Keras) — le vocabulaire dépend entièrement des données d'entraînement fournies
- **Vocabulaire figé du modèle pré-entraîné** : AutoTokenizer (Hugging Face) — **doit** correspondre exactement au modèle choisi (même vocabulaire, même découpage) ; en changer casse le modèle, les entiers ne veulent plus rien dire pour lui
:::

> [!TIP]
> Étape purement mécanique — elle ne dit rien du **sens** des mots (deux entiers voisins ne sont pas forcément des mots proches en signification), c'est le rôle de l'Embedding qui suit (cf. [Embedding](#dl-nlp-word-representation)).
