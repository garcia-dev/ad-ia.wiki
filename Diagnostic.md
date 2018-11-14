1. Créer un package nommé `diagnosis`
2. Ajouter au package une classe nommé `Diagnoser`, dont une instance est construite avec un ensemble de variables et de contraintes donnés
3. Ajouter un attribut représentant une instanciation courante des variables, et les méthodes pour la mettre à jour (ajouter/retirer un couple variable/valeur)
4. Ajouter une méthode prenant en argument un couple variable/valeur et une instanciation de certaines autres variables, et décidant si l'instanciation est incompatible avec le couple au sens de la consistance globale
5. Ajouter une méthode prenant en argument un couple variable/valeur incompatible avec l'instanciation courante (au sens des contraintes), et retournant un diagnostic de cette incompatibilité qui soit minimal au sens de l'inclusion
6. Tester
7. Ajouter une méthode prenant les mêmes arguments, et retournant un diagnostic minimal au sens de la cardinalité ; on énumérera pour cela les candidats par taille croissante, et on s'arrêtera dès que l'on trouve un diagnostic
8. Tester