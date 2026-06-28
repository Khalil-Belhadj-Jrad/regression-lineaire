# Régression linéaire — analyse critique de 10 jeux de données

Projet de stats / analyse de données dont le but n'est pas juste « ajuster une droite », mais montrer qu'un bon modèle ne se choisit pas au seul R². L'idée centrale du rapport : un R² de 0,99 peut très bien cacher un modèle qui viole toutes les hypothèses (résidus non gaussiens, hétéroscédasticité, variable mal codée...). Une lecture rigoureuse passe par les graphiques, les résidus et les bons tests, pas par un classement automatique des métriques.

## La démarche

Chaque jeu de données (data1 à data10) est passé au même crible :
1. observation graphique **avant** d'ajuster quoi que ce soit
2. estimation du modèle, R² ajusté, test de Fisher global, tests de Student
3. diagnostic des résidus : QQ-plot, résidus studentisés, test de Kolmogorov-Smirnov
4. choix du bon cadre selon les données (régression simple, quadratique, ou ANOVA quand X est qualitative)
5. sélection de variables par AIC quand il y en a plusieurs

## Ce que le rapport montre de plus intéressant

Plusieurs jeux sont des « pièges » volontaires :
- un R² élevé mais des résidus hétéroscédastiques (le modèle a l'air bon mais ne l'est pas)
- des variables explicatives quasi parfaitement corrélées (multicolinéarité, coefficients ininterprétables)
- une variable codée en entiers qui est en fait qualitative → le bon cadre est l'ANOVA, pas la régression
- une courbure nette → il faut passer en quadratique

Le rapport se termine en comparant les deux meilleurs candidats sans trancher de façon dogmatique : le « meilleur » jeu dépend de ce qu'on cherche à démontrer. Il y a aussi une partie qui questionne directement ce qu'une analyse automatique (ou une IA naïve) raterait si elle se contentait de trier par R².

## Contenu

- `rapport.pdf` — le rapport complet (cadre théorique, analyse des 10 jeux, comparaison finale, annexes avec le code R)

## Cadre

Projet réalisé en MAM3 à Polytech Nice Sophia-Antipolis. Analyses faites en R (`lm`, `step`, `ks.test`, `anova`...).
