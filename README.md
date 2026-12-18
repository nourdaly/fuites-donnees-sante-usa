# Fuites de données de santé aux États-Unis : du vol d'ordinateurs au piratage

Quand on parle de fuites de données de santé, on pense aujourd'hui aux cyberattaques contre les hôpitaux. Mais était-ce déjà le cas il y a quinze ans ? J'ai voulu vérifier avec des données réelles.

C'est mon premier projet d'analyse de données avec pandas. Je l'ai réalisé pour explorer un domaine qui m'intéresse beaucoup, la cybersécurité.

## Les données
8 188 fuites de données de santé déclarées au ministère américain de la Santé (HHS) entre 2009 et novembre 2026, dans la version préparée par DataHub : https://datahub.io/core/us-health-data-breaches

Pour chaque fuite : date, organisation, type de fuite, lieu des données touchées, nombre de personnes concernées.

Deux précautions :
- 2009 ne compte que 18 fuites (la base démarre en cours d'année), je l'ai donc exclue des comparaisons.
- 2026 s'arrête au 13 novembre, je l'ai exclue quand je compare des nombres de fuites.

## Question 1 : le piratage a-t-il remplacé le vol de matériel ?

![Évolution des causes de fuites](causes_fuites.png)

Oui, et complètement :
- En 2010, 76 % des fuites venaient d'un vol ou d'une perte de matériel (ordinateur portable, disque dur, papier). En 2025, c'est 1 %.
- Le piratage passe devant le vol en 2016, devient la première cause en 2017 et dépasse la moitié des fuites dès 2019. En 2026, il en représente 85 %.
- En nombre, on passe d'environ 8 piratages en 2010 à environ 660 en 2025.

## Question 2 : les fuites par e-mail augmentent-elles ?

![E-mail ou serveur](email_vs_serveur.png)

Oui jusqu'en 2020, mais plus depuis :
- Les fuites par e-mail passent de 6 en 2010 à 245 en 2020, puis se stabilisent entre 140 et 200 par an.
- Pendant ce temps, les fuites touchant directement les serveurs réseau explosent : de 21 en 2010 à plus de 500 par an depuis 2023, soit environ 70 % des fuites.

Une limite importante : les données indiquent où se trouvaient les informations touchées, pas comment les pirates sont entrés. L'essor des rançongiciels pourrait expliquer cette évolution, mais ce jeu de données ne permet pas de le prouver.

## Ce que j'ai fait
- Nettoyage : conversion des dates, types de colonnes, valeurs manquantes
- Regroupement des 30 combinaisons de types de fuites en 4 grandes catégories
- Analyses : tableaux croisés, regroupements par année, proportions et nombres
- Graphiques avec Matplotlib

Tout le détail est dans le notebook analyse_fuites_sante.ipynb. Il lit les données directement depuis DataHub : on peut le relancer dans Google Colab sans rien télécharger.

## Outils
Python, pandas, Matplotlib, Google Colab

## Ce que j'ai appris
Ce projet m'a appris qu'une proportion peut tromper : la part de l'e-mail baisse alors que le nombre de fuites par e-mail, lui, reste stable. J'ai aussi appris à vérifier qu'une année est complète avant de la comparer aux autres, et à distinguer ce que les données prouvent de ce qu'elles suggèrent.

## Pistes pour la suite
- Analyser le nombre de personnes touchées par fuite
- Comparer les types d'organisations (hôpitaux, assureurs, sous-traitants)

Nour Daly – L3 MIDO, Paris Dauphine – Tunis
