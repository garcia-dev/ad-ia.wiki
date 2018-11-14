1. [Backtracking](https://github.com/garcia-dev/ad-ia/wiki/Backtracking)  
2. [Planification](https://github.com/garcia-dev/ad-ia/wiki/Planification)  
3. [Extraction](https://github.com/garcia-dev/ad-ia/wiki/Extraction-de-connaissances)  
4. [Diagnostic](https://github.com/garcia-dev/ad-ia/wiki/Diagnostic)

# Représentations

Créer un package Java nommé `representations`, et y créer
- une classe Variable, possédant un nom (`String`) et un domaine (`Set<String>`)
- une interface `Constraint`, possédant des méthodes `getScope()` et `isSatisfiedBy(Map<Variable, String>)`
- une classe `AllEqualConstraint`, pour représenter les contraintes imposant qu'un ensemble donné de variables prennent la même valeur
- une classe `Rule`, pour représenter les contraintes de la forme  
`(x = a && y = b && ...) -> (z = c || t = d || ...)`
- une classe `Disjunction`, pour représenter les contraintes de la forme  
`(z = c || t = d || ...)` (réutiliser la classe Rule)
- une classe `IncompatibilityConstraint`, pour représenter les contraintes de la forme  
`!(x = a && y = b && ...)` (réutiliser la classe `Rule`)

Tester, avec des exemples bien choisis, l'implémentation de la méthode `isSatisfiedBy` dans ces classes. En particulier, pour la classe `Rule`, tester avec au moins quatre exemples différents (satisfaisant ou falsifiant la prémisse, et satisfaisant ou falsifiant la conclusion).

# Exemple
Créer un package Java nommé `examples`, et y créer une classe donnant accès à un ensemble de variables et de contraintes représentant l'exemple suivant :
- Les voitures du catalogue ont toutes le toit, le capot et le hayon de la même couleur
- Toutes vérifient qu'au moins l'un des deux côtés (gauche et droite) est de la même couleur que le toit
- Aucune n'a les deux côtés noirs
- Enfin, aucune voiture n'a à la fois un toit ouvrant et une sono

Pour la seconde contrainte, on pourra la réécrire comme un ensemble de règles (une par couleur), ou encore créer une classe `ConstraintDisjunction` permettant de représenter des contraintes consistant en la disjonction de plusieurs contraintes (design pattern « Composite »).
