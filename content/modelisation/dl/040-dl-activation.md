---
title: Fonctions d'activation
subgroup: Fondamentaux
notations: true
---

L'activation est la partie **non linéaire** d'un neurone. Sans elle, cent couches empilées ne valent qu'une seule
régression linéaire : $W_2 (W_1 x) = (W_2 W_1) x$.

![Activations et dérivées](../../diagrams/dl-activations.svg)

| Activation | Formule | Où |
|---|---|---|
| **ReLU** | $\max(0, z)$ | couches cachées, choix par défaut |
| **Leaky ReLU** | $z$ si $z > 0$, sinon $0{,}1\,z$ | contre les neurones « morts » |
| **GELU** | $z\, \Phi(z)$ | Transformers |
| **SiLU / Swish** | $z\, \sigma(z)$ | modèles récents, base de SwiGLU |
| **tanh** | $(e^z - e^{-z}) / (e^z + e^{-z})$ | dans les cellules récurrentes |
| **Sigmoïde** | $1 / (1 + e^{-z})$ | sortie d'une classification binaire |
| **Softmax** | $e^{z_c} / \sum_j e^{z_j}$ | sortie multiclasse ([démonstration](#math-ml-softmax)) |
| **Linéaire** | $z$ | sortie d'une régression |

$\Phi$ est la probabilité qu'une loi normale centrée réduite soit inférieure à $z$.

### La dérivée compte autant que la fonction

L'entraînement multiplie les dérivées d'une couche à l'autre. Celle de la sigmoïde ne dépasse pas 0,25 : après 10
couches, le signal est au plus multiplié par $0{,}25^{10} \approx 10^{-6}$. Celle de ReLU vaut 1 pour $z > 0$ : le signal
passe. [Calculs](#math-dl-activations).

> [!TIP]
> ReLU dans les couches cachées (GELU ou SwiGLU dans un Transformer). L'activation de la **dernière** couche est dictée
> par la tâche ([Construire l'architecture](#dl-architecture-rules)).

> [!WARNING]
> **Logits ou probabilités** : une dernière couche sans activation sort des *logits*, et la loss doit le savoir
> (`from_logits=True`). Avec ce réglage après un softmax ou une sigmoïde, la loss est fausse.
