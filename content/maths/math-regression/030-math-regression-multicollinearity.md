---
title: Multicolinéarité — VIF
---

Les symboles des formules sont définis dans [Notations](#math-notations).

**Multicolinéarité** — redondance entre **plusieurs** features, au-delà des simples paires détectées par une matrice de corrélation classique (deux features peuvent être peu corrélées entre elles individuellement, mais l'une être presque entièrement prédite par une **combinaison** des autres).

> [!WARNING]
> Ce n'est **pas** un problème de prédiction — le R² global reste correct. Le problème est **l'interprétation** : l'OLS ne sait plus "répartir" l'effet entre features redondantes, leurs coefficients deviennent instables (grande variance), parfois de signes contre-intuitifs (cf. [Cond. No.](#math-regression-ols-theorie-r2)).

```math
VIF_j = \dfrac{1}{1 - R_j^2}
```

Pour détecter laquelle des features pose problème (feature par feature, contrairement au Cond. No. qui est un signal global) : régresser la feature $j$ sur **toutes** les autres features, $R_j^2$ = variance de $j$ expliquée par les autres. Si $j$ est presque entièrement redondante avec les autres, $R_j^2 \to 1$ et $VIF_j \to +\infty$.

![Le VIF s’emballe](../../diagrams/reg-vif.svg)

> [!TIP]
> **Repère pratique** : VIF > 5 (parfois 10 selon les sources) signale une multicolinéarité problématique — retirer une des features redondantes, ou régulariser (Ridge gère nativement les features corrélées, cf. Régularisation, groupe ML).
