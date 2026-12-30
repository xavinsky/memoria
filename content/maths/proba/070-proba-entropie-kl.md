---
title: Entropie, cross-entropy & divergence KL
notations: true
---

```math
H(P) = -\sum_x P(x)\,\log P(x)
```

**Entropie** — imprévisibilité moyenne d'une distribution $P$ : nulle si une issue est certaine, maximale quand toutes sont équiprobables. En base 2 elle se compte en **bits** (une pièce équilibrée : 1 bit) ; en logarithme naturel, en **nats**.

```math
H(P,Q) = -\sum_x P(x)\,\log Q(x)
```

**Cross-entropy** — coût moyen quand les données suivent $P$ mais qu'on les décrit avec $Q$. C'est la loss de classification : $P$ = la vraie classe (one-hot), $Q$ = les probabilités du modèle (cf. [Log-Loss](#math-regression-log-loss-derivation)).

```math
D_{KL}(P \parallel Q) = \sum_x P(x)\,\log\dfrac{P(x)}{Q(x)} = H(P,Q) - H(P)
```

**Divergence de Kullback-Leibler** — surcoût dû à l'usage de $Q$ à la place de $P$ : toujours ≥ 0, nulle seulement si $P = Q$. Quand $P$ est fixe, minimiser la cross-entropy revient à minimiser la KL.

> [!WARNING]
> **Pas une distance** : $D_{KL}(P \parallel Q) \ne D_{KL}(Q \parallel P)$. Et elle devient infinie si $Q(x)=0$ là où $P(x)>0$.

![Trois entropies](../../diagrams/proba-entropy.svg)

**Exemple** : $P = (0{,}5 ; 0{,}25 ; 0{,}25)$ a une entropie de 1,5 bit. Le décrire avec $Q$ uniforme coûte
$\log_2 3 = 1{,}585$ bit ; la divergence KL vaut la différence, 0,085 bit. Pourquoi elle n'est jamais négative :
[démonstration](#math-proba-kl).

:::compare
- **[Distillation](#mlops-model-compression)** : l'élève minimise sa KL avec la distribution du professeur
- **[VAE](#dl-autoencoder-applications)** : un terme KL rapproche l'espace latent d'une loi normale
- **t-SNE** : cherche en 2D des voisinages dont la KL avec ceux d'origine est faible
- **RL et préférences (PPO, DPO)** : une pénalité ou un lien avec la KL retient le modèle près du modèle de départ
:::

```
from scipy.stats import entropy
**entropy**(p)       # H(P), en nats ; base=2 pour des bits
**entropy**(p, q)    # divergence KL de P vers Q
```
