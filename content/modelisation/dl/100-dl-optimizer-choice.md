---
title: Choisir un optimizer — Momentum, AdaGrad, RMSProp, Adam
subgroup: Optimisation
notations: true
---

[[P:SGD]] · [[P:RMSprop]] · [[P:Adagrad]] · [[P:Adam]]

L'**optimiseur** transforme le gradient en déplacement des poids. Les vallées allongées et les plateaux ralentissent la
descente simple.

![Trois trajectoires dans une vallée](../../diagrams/dl-optimizers.svg)

### Les règles de mise à jour

$g_t$ est le gradient à l'étape $t$, $\eta$ le learning rate, $\epsilon$ un très petit nombre contre la division par 0.

| Optimiseur | Mise à jour | Idée |
|---|---|---|
| **SGD** | $\theta \leftarrow \theta - \eta\, g_t$ | suivre la pente |
| **Momentum** | $m_t = \beta m_{t-1} + g_t$ ; $\theta \leftarrow \theta - \eta\, m_t$ | garder son élan |
| **AdaGrad** | $v_t = v_{t-1} + g_t^2$ ; $\theta \leftarrow \theta - \eta\, g_t / (\sqrt{v_t} + \epsilon)$ | ralentir les poids souvent modifiés |
| **RMSProp** | $v_t = \rho v_{t-1} + (1-\rho)\, g_t^2$ ; même pas qu'AdaGrad | oublier les vieux gradients |
| **Adam** | voir ci-dessous | élan et pas par poids |

### Adam, pas à pas

1. Moyenne glissante du gradient : $m_t = \beta_1 m_{t-1} + (1-\beta_1)\, g_t$.
2. Moyenne glissante de son carré : $v_t = \beta_2 v_{t-1} + (1-\beta_2)\, g_t^2$.
3. Corriger le départ à 0 : $\hat m_t = m_t / (1-\beta_1^t)$ et $\hat v_t = v_t / (1-\beta_2^t)$.
4. Avancer : $\theta \leftarrow \theta - \eta\, \hat m_t / (\sqrt{\hat v_t} + \epsilon)$.

Valeurs par défaut : $\beta_1 = 0{,}9$, $\beta_2 = 0{,}999$. À la première étape, $\hat m = g$ et $\hat v = g^2$ : le pas
vaut presque exactement $\eta$, **quelle que soit la taille du gradient**.

**AdamW** retire en plus $\eta\, \lambda\, \theta$ à chaque étape (*weight decay* découplé du gradient) : le choix courant
pour les Transformers.

> [!TIP]
> Commencer avec `optimizer='adam'`. Pour changer le learning rate, passer une instance :
> `optimizers.Adam(learning_rate=0.01)`. Il varie souvent pendant l'entraînement : montée (*warmup*) puis décroissance en
> cosinus.
