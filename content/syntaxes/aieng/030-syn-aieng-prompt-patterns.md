---
title: Prompt Engineering — patterns concrets
subgroup: Fondamentaux
type: syntax
---

## Format Instruction/Sortie (réponse structurée)
Syntaxe: f"Instruct: {question}\n**Output**:"
Résultat: format d'un **modèle de base** précis (Phi-2), qui le pousse à répondre plutôt qu'à continuer la question ; sur un modèle instruct, il remplace le gabarit attendu et dégrade la réponse (ligne suivante)

## Mettre en forme le prompt d'un modèle instruct (chat)
Syntaxe:
```
texte = tokenizer.**apply_chat_template**(
    [{"role": "user", "content": question}],
    tokenize=False, add_generation_prompt=True,
)
```
Résultat: applique le gabarit de conversation propre au modèle (transformers) ; add_generation_prompt ouvre le tour de réponse

## Forcer un raisonnement étape par étape
Syntaxe: question + " **Solve step by step.**"
Résultat: sur un petit modèle, ce raisonnement n'est pas toujours implicite (contrairement à un gros LLM) — à demander explicitement

## Forcer une réponse concise (1 mot/1 label)
Syntaxe: f"Classify the sentiment as Positive/Negative:\n{text}\n\n**Sentiment:**"
Résultat: terminer le prompt par le début du format de réponse attendu (ici juste avant le label) pousse le modèle à continuer directement par ce mot, au lieu de répéter toute la consigne

## Guider une génération de code
Syntaxe: code_start + '\n    """**Docstring décrivant précisément le comportement attendu**"""'
Résultat: une docstring précise (API à utiliser, comportement des paramètres) donne beaucoup plus de matière au modèle qu'une simple signature de fonction
