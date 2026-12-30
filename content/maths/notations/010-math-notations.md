---
title: Notations
---

Les symboles employés dans les formules, à lire comme une légende.

### Données

| Symbole | Se lit | Ce que c'est |
|---|---|---|
| $n$ | | le nombre d'observations (les lignes du tableau de données) |
| $p$ | | le nombre de variables |
| $x$ | | une variable connue, par exemple la surface ; $x_1, x_2$ quand il y en a plusieurs |
| $x_i$ | x indice i | la valeur de $x$ pour l'observation numéro $i$ |
| $\bar x$ | x barre | la moyenne des $x$ |
| $X$ | grand X | le tableau de toutes les variables : $n$ lignes, et $p + 1$ colonnes avec la colonne de 1 |
| $y$ | | la vraie valeur, celle qu'on veut apprendre à prédire (le prix) |

### Modèle

| Symbole | Se lit | Ce que c'est |
|---|---|---|
| $\hat y$ | y chapeau | la valeur prédite par le modèle |
| $e_i$ | | l'écart de l'observation $i$ : $\hat y_i - y_i$ |
| $\beta_0$ | bêta zéro | la constante, ou ordonnée à l'origine : la valeur prédite quand les variables valent 0 |
| $\beta_1$ | bêta un | le coefficient de $x_1$ : la pente, quand il n'y a qu'une variable |
| $\beta$ | bêta | tous les coefficients réunis, de $\beta_0$ à $\beta_p$ |

Les coefficients sont parfois notés $\theta$ (thêta) au lieu de $\beta$.

### Apprentissage

| Symbole | Se lit | Ce que c'est |
|---|---|---|
| $g$ | | le gradient : dans quel sens et à quel point l'erreur change quand on modifie un coefficient |
| $\alpha$ | alpha | le taux d'apprentissage : la longueur du pas à chaque correction |
| $\eta$ | êta | autre nom du taux d'apprentissage |
| $L$ | | la fonction de perte (*loss*) : le nombre qui mesure l'erreur du modèle |
| $\nabla L$ | nabla L | le gradient de la perte, pour tous les coefficients à la fois |
| $\beta^{(k)}$ | | les coefficients après $k$ corrections |

Dans la régularisation (Ridge, Lasso), $\alpha$ désigne autre chose : la force de la pénalité ; et $\lambda$ (lambda) la
part de chaque pénalité dans ElasticNet.

### Matrices

| Symbole | Se lit | Ce que c'est |
|---|---|---|
| $X^\top$ | X transposé | $X$ dont les lignes deviennent les colonnes |
| $(X^\top X)^{-1}$ | | l'inverse de la matrice $X^\top X$, l'équivalent de « diviser par » pour un tableau |
| $\lVert v \rVert^2$ | norme de v au carré | la somme des carrés des éléments de $v$, égale à $v^\top v$ |
| $u$ | | le vecteur des erreurs, $y - X\beta$ |

### Classification

| Symbole | Se lit | Ce que c'est |
|---|---|---|
| $\hat p$ | p chapeau | la probabilité prédite d'être dans la classe 1 ; la vraie classe $y$ vaut alors 0 ou 1 |
| $\sigma$ | sigma | la sigmoïde, qui ramène tout nombre entre 0 et 1 |
| $e$ | | la constante d'Euler, environ 2,718 (à ne pas confondre avec l'écart $e_i$) |

### Modèles de machine learning

| Symbole | Se lit | Ce que c'est |
|---|---|---|
| $I$ | | la matrice identité : des 1 sur la diagonale, des 0 ailleurs |
| $w$, $b$ | | les poids et le biais d'une frontière $w^\top x + b$ (SVM, réseaux) : l'équivalent de $\beta$ et $\beta_0$ |
| $\xi_i$ | ksi | l'écart toléré pour le point $i$ (SVM) |
| $C$ | | le coût d'une erreur (SVM) ; l'inverse de la force de régularisation |
| $\gamma$ | gamma | la portée d'un noyau |
| $K(a,b)$ | | un noyau : une similarité entre deux points |
| $\varphi$ | phi | une transformation des variables |
| $k$ | | un nombre de classes, de voisins ou de groupes, selon la page |
| $\mathbb{1}_{c}$ | indicatrice | vaut 1 si la condition $c$ est vraie, 0 sinon |
| $p_c$ | | la proportion (ou probabilité) de la classe $c$ |
| $B$, $M$ | | le nombre de modèles d'un ensemble, d'étapes de boosting |
| $F_m$, $h_m$ | | le modèle après $m$ étapes, l'arbre ajouté à l'étape $m$ |
| $\rho$ | rhô | un coefficient de corrélation |
| $r_i$ | | un résidu (arbres, boosting) ; une récompense ou une note selon la page |
| $\mu_j$ | mu | un centre ou une moyenne |
| $C_j$, $\lvert C_j \rvert$ | | le groupe $j$, son nombre de points |
| $\Sigma$ | Sigma | la matrice de covariance (à ne pas confondre avec le signe de somme $\sum$) |
| $\lambda$ | lambda | une valeur propre (PCA), un multiplicateur de Lagrange, un dosage selon la page |

### Réseaux de neurones

| Symbole | Se lit | Ce que c'est |
|---|---|---|
| $W_l$, $b_l$ | | les poids et les biais de la couche $l$ |
| $z_l$, $a_l$ | | la somme pondérée et la sortie (après activation) de la couche $l$ |
| $\theta$ | thêta | tous les paramètres du réseau |
| $f$, $f'$ | | la fonction d'activation et sa dérivée |
| $\delta_l$ | delta | la dérivée de la perte par rapport à $z_l$ |
| $\odot$ | | le produit élément par élément |
| $g_t$, $m_t$, $v_t$ | | le gradient à l'étape $t$, sa moyenne glissante, celle de son carré |
| $\epsilon$ | epsilon | un très petit nombre, ou un bruit selon la page |
| $\Phi$ | Phi | la fonction de répartition de la loi normale centrée réduite |
| $h_t$, $c_t$ | | l'état caché et la mémoire d'un réseau récurrent au pas $t$ |
| $f_t$, $i_t$, $o_t$, $z_t$ | | les portes d'un LSTM ou d'un GRU, entre 0 et 1 |
| $q$, $k$, $v$ | query, key, value | les trois vecteurs d'un token pour l'attention |
| $d_k$, $d_{model}$ | | la taille des keys d'une tête, celle des vecteurs du modèle |
| $E[\cdot]$, $Var$ | | l'espérance (moyenne théorique) et la variance |

### Modèles génératifs

| Symbole | Se lit | Ce que c'est |
|---|---|---|
| $z$ | | le code latent d'un autoencodeur, le bruit d'entrée d'un GAN, une somme pondérée selon la page |
| $\mathcal N(\mu, \sigma^2)$ | | la loi normale de moyenne $\mu$ et de variance $\sigma^2$ |
| $\beta_t$, $\alpha_t$, $\bar\alpha_t$ | | en diffusion : la dose de bruit du pas $t$, $1 - \beta_t$, et le produit des $\alpha$ |
| $D$, $G$ | | le discriminateur et le générateur d'un GAN |

### Reinforcement learning

| Symbole | Se lit | Ce que c'est |
|---|---|---|
| $s$, $a$, $r$, $s'$ | | un état, une action, une récompense, l'état suivant |
| $\pi(a \mid s)$ | pi | la politique : la probabilité de l'action $a$ dans l'état $s$ |
| $G_t$ | | le retour : la somme actualisée des récompenses après l'instant $t$ |
| $\gamma$ | gamma | le facteur d'actualisation, entre 0 et 1 |
| $V(s)$, $Q(s,a)$ | | la valeur d'un état, d'une action dans un état |
| $\varepsilon$ | epsilon | la probabilité d'explorer |
| $\theta^-$ | | les poids du réseau cible |
| $A_t$ | | l'avantage : ce que l'action a apporté de plus que prévu |

### Séries temporelles et texte

| Symbole | Se lit | Ce que c'est |
|---|---|---|
| $Y_t$ | | la valeur de la série à l'instant $t$ |
| $\Delta Y_t$ | delta | la différence $Y_t - Y_{t-1}$ |
| $\epsilon_t$ | epsilon | le choc imprévisible de l'instant $t$ |
| $p$, $d$, $q$ | | les ordres d'un ARIMA : retards, différenciations, chocs |
| $\gamma_k$ | gamma | l'autocovariance au lag $k$ (séries temporelles) |
| $\phi$ | phi | un coefficient de moyenne mobile |
| $tf$, $idf$, $df$ | | fréquence d'un mot dans un document, rareté dans le corpus, nombre de documents qui le contiennent |
| $\theta_d$, $\varphi_t$ | | en LDA : les thèmes d'un document, les mots d'un thème |

### Entraînement et test

| Symbole | Se lit | Ce que c'est |
|---|---|---|
| $\eta$ | êta | le taux d'apprentissage : la taille des pas |
| $\nabla L$ | gradient de L | le vecteur des dérivées de la perte |
| $\lVert v \rVert$ | norme | la longueur d'un vecteur |
| $K$, $s_k$ | | le nombre de plis d'une validation croisée, le score du pli $k$ |
| $\sigma^2$ | sigma carré | la variance du bruit des données |
