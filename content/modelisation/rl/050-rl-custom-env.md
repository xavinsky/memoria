---
title: Créer son propre environnement Gymnasium
subgroup: Reinforcement Learning
---

Pour entraîner un agent sur une tâche qui n'existe pas déjà dans le catalogue Gymnasium (cf. [syntaxe](#syn-rl-custom-env)), on définit son propre environnement en sous-classant `gym.Env` — l'agent (DQN, Stable Baselines3...) l'utilise ensuite exactement comme un environnement prêt à l'emploi.

![Une grille](../../diagrams/rl-gridworld.svg)

1. **Définir les espaces** dans `__init__` : `action_space` (les actions possibles) et `observation_space` (la forme d'une observation) — `Discrete(n)` pour un choix parmi n valeurs, `Box(low, high, shape)` pour un vecteur borné, `Dict({...})` pour combiner plusieurs sous-espaces (ex: position de l'agent + position de la cible)
2. **`reset(seed, options)`** : réinitialise l'état interne à chaque nouvel épisode, renvoie `(observation, info)`
3. **`step(action)`** : applique l'action, calcule la récompense et si l'épisode est terminé, renvoie `(observation, reward, terminated, truncated, info)` — même signature qu'un environnement Gymnasium natif
4. **`render()`** (optionnel) : affichage visuel de l'état courant, pour debug/démo

Cette grille en code :

```
class Grille(gym.**Env**):
    def __init__(self):
        self.action_space = spaces.**Discrete**(4)
        self.observation_space = spaces.**Box**(0, 4, shape=(4,), dtype=int)   # agent et cible
    def **reset**(self, seed=None, options=None):
        super().reset(seed=seed)
        self.agent, self.cible, self.t = np.array([0, 0]), np.array([4, 4]), 0
        return self._obs(), {}
    def **step**(self, action):
        pas = np.array([(0, 1), (0, -1), (-1, 0), (1, 0)][action])
        self.agent, self.t = np.clip(self.agent + pas, 0, 4), self.t + 1
        gagne = bool((self.agent == self.cible).all())
        return self._obs(), 1.0 if gagne else -0.01, gagne, self.t >= 50, {}
    def _obs(self):
        return np.concatenate([self.agent, self.cible])
```

Le petit coût à chaque pas pousse à prendre le chemin le plus court.

> [!WARNING]
> Si `observation_space` est un `Dict` (plusieurs entrées combinées), la policy `"MlpPolicy"` (réseau Dense classique, cf. [DQN](#rl-dqn)) ne fonctionne **pas** — elle lève une `ValueError`. Utiliser `"MultiInputPolicy"` à la place, qui sait traiter une observation composée de plusieurs sous-tableaux.

> [!TIP]
> Un `VecEnv` (`make_vec_env`/`DummyVecEnv`) fait un AUTO-RESET silencieux dès que `done=True` : l'`observation` renvoyée par `.step()` appartient déjà au **nouvel** épisode, alors que `reward`/`done`/`info` décrivent encore l'ancien — l'observation réellement terminale reste accessible dans `info[0]['terminal_observation']`.
