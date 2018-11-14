# Algorithmes simples

- Écrire une classe `BooleanDatabase` dont une instance contiendra une liste de variables, et une liste de transactions, chacune représentée par un dictionnaire (`Map`) variable / valeur ; on se limitera à des variables boolénnes, dont les valeurs pourront être par exemple les chaînes de caractères "`0`" ou "`1`"
- Écrire une classe `FrequentItemsetMiner`, possédant un attribut de type `BooleanDatabase` et une méthode `frequentItemsets` prenant en argument une fréquence minimale, et retournant une `Map` ayant pour clefs des itemsets (`Set<Variable>`) et pour valeurs, leurs fréquences
- Tester sur les petits exemples vus en cours
- Écrire une classe `AssociationRuleMiner`, possédant un attribut de type `Map<Set<Variable>, Integer>` représentant des itemsets fréquents et leurs fréquences, et une méthode permettant de calculer les règles d'association fréquentes et valides pour des seuils donnés de fréquence minimale et de confiance minimale
- Tester sur les petits exemples vus en cours

# Bases de données non booléennes

On souhaite maintenant appliquer l'extraction à des exemples de voitures. Pour cela, une base de données est fournie ci-dessous, au format CSV suivant :
```
nom_variable_1;nom_variable_2;...;nom_variable_n;
valeur_1a;valeur_2a;...;valeur_na;
valeur_1b;valeur_2b;...;valeur_na;
valeur_1b;valeur_2c;...;valeur_na;
valeur_1c;valeur_2a;...;valeur_nb;
...
```
où la première ligne donne le nom des variables et chaque ligne suivante donne une transaction.

- Écrire une classe `Database` pour représenter une base de données non nécessairement booléenne
- Écrire une méthode permettant de transformer une base de données non booléenne en une base de données booléennes, en créant une variable booléenne par couple variable/valeur et en transcrivant les transactions
- Écrire une classe permettant de charger une base de données à partir d'un fichier ; on pourra s'inspirer du code de la classe `DBReader` fournie ci-dessous
- Écrire une classe exécutable permettant d'extraire des connaissances de la base fournie, avec différents paramètres ; que retrouve-t-on, et qu'apprend-on de nouveau sur cette base de données ?