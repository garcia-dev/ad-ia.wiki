# Représentation des objets et contraintes

## Représentations

Créer un package Java nommé `representations`, et y créer
- une classe Variable, possédant un nom (`String`) et un domaine (`Set<String>`)
- une interface `Constraint`, possédant des méthodes `getScope()` et `isSatisfiedBy(Map<Variable, String>)`
- une classe `AllEqualConstraint`, pour représenter les contraintes imposant qu'un ensemble donné de variables prennent la même valeur
- une classe `Rule`, pour représenter les contraintes de la forme `(x = a && y = b && ...) -> (z = c || t = d || ...)`
- une classe `Disjunction`, pour représenter les contraintes de la forme `(z = c || t = d || ...)` (réutiliser la classe Rule)
- une classe `IncompatibilityConstraint`, pour représenter les contraintes de la forme ! `(x = a && y = b && ...)` (réutiliser la classe `Rule`)

Tester, avec des exemples bien choisis, l'implémentation de la méthode `isSatisfiedBy` dans ces classes. En particulier, pour la classe `Rule`, tester avec au moins quatre exemples différents (satisfaisant ou falsifiant la prémisse, et satisfaisant ou falsifiant la conclusion).

## Exemple
Créer un package Java nommé `examples`, et y créer une classe donnant accès à un ensemble de variables et de contraintes représentant l'exemple suivant :
- Les voitures du catalogue ont toutes le toit, le capot et le hayon de la même couleur
- Toutes vérifient qu'au moins l'un des deux côtés (gauche et droite) est de la même couleur que le toit
- Aucune n'a les deux côtés noirs
- Enfin, aucune voiture n'a à la fois un toit ouvrant et une sono

Pour la seconde contrainte, on pourra la réécrire comme un ensemble de règles (une par couleur), ou encore créer une classe `ConstraintDisjunction` permettant de représenter des contraintes consistant en la disjonction de plusieurs contraintes (design pattern « Composite »).


# Backtracking 
Créer un package Java nommé ppc, et y créer
- Une classe nommée `Backtracking` qui prend en paramètre de constructeur les variables et les contraintes.
- Avec une méthode `solution()` qui ressort la prochaine solution du CSP, ou `null` s’il n’y en a plus.
- En utilisant l'algorithme de backtracking

Appliquez cette résolution à vos variables et contrainte de l'exemple de voiture,  
le but est d’énumérer toutes les solutions possibles, c'est-à-dire toutes les configuration de voiture respectant les directives de l'exemple.