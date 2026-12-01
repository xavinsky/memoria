---
title: Intervalle de confiance
---

```math
\mu = \bar x \pm z^* \dfrac{\sigma}{\sqrt n}
```

```
from scipy.stats import norm
mu_estim = norm(x_bar, sigma / np.sqrt(n))
lower = mu_estim.**ppf**((1 - confidence) / 2)
upper = mu_estim.**ppf**((1 + confidence) / 2)
```

**Intervalle de confiance pour μ** — s'appuie directement sur le TCL (cf. [Loi normale, LGN & TCL](#inference-loi-normale)) : $\bar X \approx \mathcal N(\mu, \sigma^2/n)$, donc $\mu$ est probablement proche de $\bar x$ (notre MLE), à $z^*\sigma/\sqrt n$ près. Ex: n=1000, x̄=170cm, s=20cm → IC95% = [168.8, 171.2]cm.

> [!TIP]
> ✅ "si on répétait l'échantillonnage plein de fois, 95% des intervalles construits contiendraient la vraie valeur μ"<br>❌ **pas** "il y a 95% de chances que μ soit dans cet intervalle" — μ n'est pas aléatoire, c'est une valeur fixe (inconnue) ; c'est l'intervalle qui varie d'un échantillon à l'autre.

:::compare
- **1σ (68%)** : "likely"
- **90%** : "very likely"
- **2σ (95%)** : "extremely likely"
- **3σ (99.7%)** : "virtually certain"
- **5σ** : seuil de "découverte" en physique des particules expérimentale
:::

**Taille d'échantillon n suffisante pour appliquer le TCL** (repères d'usage, pas des théorèmes : plus la loi est asymétrique, plus il faut d'observations) : n > 30 → le TCL s'applique, on peut utiliser l'écart-type d'échantillon s pour approximer σ. n > 10 **et** données non skewed / sans outliers → le TCL s'applique encore. Population déjà connue comme normale → le TCL s'applique quel que soit n, même très petit (à part : n < 10% × N pour considérer les tirages indépendants même sans remise).

> [!WARNING]
> ⚠️ Quand σ est **inconnu** et remplacé par s, l'intervalle exact (population normale) utilise le quantile de **Student** à la place de $z^*$, d'autant plus utile que n est petit (cf. [t-test](#inference-t-test)).
