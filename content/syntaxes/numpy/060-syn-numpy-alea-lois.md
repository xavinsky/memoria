---
title: Tirages aléatoires (lois usuelles)
type: syntax
---

## Créer un générateur aléatoire reproductible
Syntaxe: rng = np.random.**default_rng**(seed=42)
Résultat: API recommandée : un objet indépendant, sans état global ; les lignes suivantes montrent l'ancienne forme barrée

## Entier aléatoire entre low (inclus) et high (exclu)
Syntaxe: rng.**integers**(1, 6+1)
Incorrect: np.random.randint(1, 6+1)
Résultat: int aléatoire entre 1 et 6 (ex: lancer de dé)

## Plusieurs tirages d'un coup
Syntaxe: rng.**integers**(1, 6+1, size=3)
Incorrect: np.random.randint(1, 6+1, 3)
Résultat: array de 3 entiers aléatoires

## Tirage(s) suivant une loi Binomiale(n,p)
Syntaxe: rng.**binomial**(n=10, p=0.7, size=20)
Incorrect: np.random.binomial(n=10, p=0.7, size=20)
Résultat: array de 20 résultats, chacun = nb de succès sur n essais

## N valeurs régulières pour tracer une courbe continue
Syntaxe: **np.linspace**(mu - 4*sigma, mu + 4*sigma, 1000)
Résultat: array de 1000 valeurs, utile pour une pdf
