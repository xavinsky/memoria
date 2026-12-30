# Memoℝᴵᴬ

**MemorIA** : l'IA expliquée en français, pour comprendre la modélisation IA et la mettre en œuvre :
Machine Learning, Deep Learning, Reinforcement Learning, maths associées, AI Engineering (LLM, RAG,
agents), MLOps et infrastructure.

**Site : https://tekio.org/memoria/**

Chaque notion tient en une carte qui l'explique (schéma, algorithme, formules, exemple) et renvoie
vers celles dont elle dépend ; les démonstrations sont dans Maths. Python, SQL, Linux et le cloud sont supposés connus ; seules leurs spécificités IA
sont traitées.

## Contenu

| Onglet | Contenu |
|---|---|
| Accueil | Objectif du site, démarche de modélisation pas à pas, contenu des onglets |
| Modélisation | ML, DL, RL : algorithmes, architectures, entraînement, métriques |
| Maths | Statistiques, probabilités, inférence, algèbre linéaire, régression, signal |
| Industrialisation | LLM, RAG, agents, sécurité des modèles, MLOps, infrastructure et GPU |
| Syntaxes | Appels de fonctions par librairie : NumPy, Pandas, Scikit-learn, Keras, LangChain... |
| Lexique | Glossaire des termes et sigles, chacun lié à sa carte |
| Refs | Documentation officielle, cheat sheets, articles, sources de données |

Recherche plein texte sur tout le site, liens croisés entre onglets, thème clair/sombre.

## Fonctionnement

Le contenu s'écrit en Markdown dans `content/` (format décrit dans
[`content/README.md`](content/README.md)). `build/build.py` en tire, par [moteur-publication](https://github.com/xavinsky/moteur-publication) (format `cartes`, réglages sous la clé `moteur` de `content/site.yml`),
une page HTML par section, `www/data/content.js` (plan du site) et `www/data/search.js` (recherche). Le site
s'ouvre aussi en `file://` sans serveur.

```bash
pip install -r requirements.txt
python3 build/build.py      # puis ouvrir www/index.html
```

À chaque push sur `main`, le workflow `.github/workflows/pages.yml` lance le build et publie `www/`
sur GitHub Pages.

## Autres projets IA de tekio.org

- [ExemplIA](https://tekio.org/exemplia/) — usage des LLM en entreprise, sur modèles locaux, avec
  garde, évaluation et observabilité intégrées.
- [AmeliorIA](https://tekio.org/amelioria/) — améliorer un modèle d'IA existant sans le
  réentraîner de zéro : 20 méthodes, un exemple exécutable et mesuré par méthode.
- [MemorIA GCP](https://tekio.org/memoria-gcp/) — aide-mémoire data, IA et DevOps sur Google
  Cloud.

## Licence

[MIT](LICENSE).
