---
title: Encodage cyclique — variables périodiques
subgroup: Data Preparation
---

Une variable **cyclique** (heure, jour de la semaine, mois, angle) pose un problème si on la laisse en valeur brute : sa valeur numérique masque la proximité entre la **fin** et le **début** du cycle. Ex: 23h et 0h sont voisines dans le temps, mais 23 et 0 sont numériquement aux deux extrêmes opposés pour le modèle.

```math
x_{sin} = \sin\!\left(\dfrac{2\pi \cdot x}{période}\right) \qquad x_{cos} = \cos\!\left(\dfrac{2\pi \cdot x}{période}\right)
```

Remplacer la variable par **ce couple** de deux colonnes place chaque valeur sur un cercle plutôt que sur une droite — deux valeurs voisines sur le cercle restent numériquement voisines, même à cheval sur la frontière du cycle (23h → (sin≈-0.26, cos≈0.97) et 0h → (sin=0, cos=1), très proches).

![Les heures sur un cercle](../../diagrams/ml-cyclical.svg)

| Heure | sin | cos |
|---|---|---|
| 0 h | 0 | 1 |
| 6 h | 1 | 0 |
| 12 h | 0 | −1 |
| 23 h | −0,26 | 0,97 |

La distance entre 23 h et 0 h sur le cercle vaut 0,26, contre 2 entre 0 h et 12 h.

> [!TIP]
> Une seule colonne (sin **ou** cos) ne suffit pas : plusieurs heures partagent le même sinus (ex: 6h et 18h) — il faut le **couple** (sin, cos) pour identifier une position unique sur le cercle.
