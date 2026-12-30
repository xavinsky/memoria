---
title: Forward & Backward Propagation
subgroup: Optimisation
notations: true
---

Pour corriger les poids, il faut savoir comment la perte change avec **chacun** d'eux. La **rétropropagation** calcule
toutes ces dérivées en une seule passe, de la sortie vers l'entrée.

![Aller et retour sur un petit réseau](../../diagrams/dl-backprop.svg)

### L'algorithme

1. **Aller** : calculer chaque couche à partir de la précédente et garder les valeurs intermédiaires.
2. Calculer la dérivée de la perte par rapport à la sortie.
3. **Retour** : pour chaque couche, de la dernière à la première, multiplier par la dérivée de l'activation puis par les
   poids ([règle de la chaîne](#math-dl-backprop)).
4. Mettre à jour tous les poids : $\theta \leftarrow \theta - \eta\, \nabla_\theta L$.

### L'exemple en chiffres

Entrée $x = 1$, cible $y = 1$, poids $w_1 = 0{,}5$, $b_1 = 0$, $w_2 = 2$, $b_2 = -0{,}5$, perte $\tfrac12(\hat y - y)^2$.

| Dérivée | Calcul | Valeur |
|---|---|---|
| $\partial L / \partial \hat y$ | $\hat y - y$ | −0,255 |
| $\partial L / \partial w_2$ | $(\hat y - y)\, h$ | −0,159 |
| $\partial L / \partial h$ | $(\hat y - y)\, w_2$ | −0,510 |
| $\partial L / \partial z$ | $\partial L/\partial h \times h(1-h)$ | −0,120 |
| $\partial L / \partial w_1$ | $\partial L/\partial z \times x$ | −0,120 |

Une mise à jour avec $\eta = 0{,}5$ donne $w_1 = 0{,}560$, $b_1 = 0{,}060$, $w_2 = 2{,}079$, $b_2 = -0{,}372$, et la
perte tombe de 0,0325 à 0,0002.

Calculer chaque dérivée séparément demanderait une passe par paramètre. En repartant de la sortie, chaque résultat sert
au suivant : le tout coûte à peu près deux passes.

> [!WARNING]
> **Gradient qui s'éteint** : multipliées couche après couche, les dérivées peuvent devenir minuscules, et les premières
> couches n'apprennent plus ([pourquoi](#math-dl-activations)).
