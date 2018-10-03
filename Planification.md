## 1. Implémentation d’un problème de planification

En vous fondant sur le travail d’implémentation d’un problème de satisfaction de contrainte, implémentez un problème de planification dans un paquetage `planning`. Vous devez développer :
- Une classe `State` qui représente une affectation d’un ensemble de `Variable`.
- Une classe `Action` qui représente (comme son nom l’indique) une action. Cette classe doit permettre d’exprimer des affectations de `Variable` représentant les préconditions et les effets. Pensez à utiliser ou vous inspirer de la classe `Rule`.
- Une classe `PlanningProblem` qui représente un problème de planification. Cette classe doit permettre d’exprimer l’état initial, les états finaux et la liste des actions à disposition du planificateur.

Implémentez les fonctions (au bon niveau dans la hiérarchie des classes) :
- `isApplicable` qui vérifie si une action est applicable dans un état donné ;
- `satisfies` qui vérifie si un état donné satisfait les états finaux ;
- `apply` qui applique une action donnée dans un état donné.

Les deux premières fonctions retournent un booléen. Pour la dernière fonction, vous prendrez garde à bien retourner une nouvelle instance de l’état.

## 2. Application : une chaîne de montage de voiture

Dans le paquetage `example`, implémentez un classe `AssemblyLine` qui simule une chaîne de montage (simplifiée !) de voiture. Une voiture est définie par :

1. des variables booléennes indiquant la présence ou non de diverses pièces :
    - `HAS_CHASSIS`,
    - `HAS_FRONT_LEFT_WHEEL`, `HAS_FRONT_RIGHT_WHEEL`,
    - `HAS_REAR_LEFT_WHEEL`, `HAS_REAR_RIGHT_WHEEL`,
    - `HAS_BODY`.

2. des variables indiquant la couleur de chaque roue (un ensemble de variable nommées `X_Y_WHEEL_COLOR`) et de chaque côté de la carrosserie (un ensemble de variables nommées `{FRONT, LEFT, REAR, RIGHT, ROOF}_COLOR`) prenant leur valeur dans le domaine :  
`ALL_COLORS = {GRAY, BLACK, WHITE, RED, GREEN, BLUE, ORANGE, YELLOW}`

3. des actions qui installent des pièces ou qui peignent des pièces (uniquement si elles sont installées).
    - des actions d’installation d’une pièce unique, sachant qu’installer le chassis n’a aucune précondition mais installer n’importe quelle autre pièce nécessite la présence du chassis,
    - des actions d’installation parallèle : un robot peut placer d’un seul coup les deux roues de gauche, les deux roues de droite, les deux roues de l’arrière ou les deux roues de l’avant,
    - des actions de peinture précises qui peignent le toit si la carrosserie est installée,
    - des actions de peinture à large effet qui peignent d’un coup un côté de la voiture en éclaboussant le toit. Par exemple :
        - `PAINT_FRONT` peint la carrosserie avant et le toit,
        - `PAINT_LEFT` peint la gauche de la carrosserie, les deux roues de gauche et le toit,
        - etc.

Au besoin implémentez d’autres variables d’états, d’autres règles et d’autres actions afin d’enrichir le problème.

## 3. Instanciation d’un problème de planification

Implémentez dans `AssemblyLine` une fonction qui génère aléatoirement un état but cohérent : une voiture doit avoir tous les composants avec une couleur (plusieurs composants peuvent avoir une même couleur). Les états initiaux sont toujours les mêmes : aucune pièce n’est présente et toutes les pièces sont grises.

## 4. Implémentation des algorithmes de résolution

Implémentez dans la classe PlanningProblem les trois algorithmes suivants :
1. recherche en profondeur ;
2. recherche en profondeur itérative ;
3. recherche en largeur.

Afin d’expérimenter ces algorithmes, implémentez des _sondes_ qui comptent le nombre de nœuds explorés par chaque algorithme. Générez un grand nombre de problèmes et calculez, pour chaque algorithme, le nombre moyen de nœuds explorés avant d’atteindre un but. Indiquez les résultats dans un commentaire d’en-tête de votre classe `PlanningProblem`.

## 5. Implémentation du coût des actions

Étendez la classe `PlanningProblem` en une classe `PlanningProblemWithCost` qui intègre une fonction de coût pour chaque action. Donnez un coût à toutes les actions :
- les actions d’installation d’une pièce unique coûtent 2 ;
- les actions d’installation parallèle de deux roues coûtent 1 ;
- les actions de peinture précise du toit coûtent 2 ;
- les actions de peinture à large effet coûtent 1.

## 6. Implémentation des algorithmes de recherche

Implémentez les deux algorithmes suivants :
1. algorithme de Dijkstra ;
2. algorithme A*.

Pour l’algorithme A*, implémentez un patron de conception de type stratégie appelé `Heuristic`. Cette classe doit contenir les méthodes permettant de calculer l’heuristique associée à un état. Définissez deux heuristiques :
1. `SimpleHeuristic` qui compte le nombre de pièces de la mauvaise couleur.
2. `InformedHeuristic` qui doit être plus informée que `SimpleHeuristic`.

Réutilisez les sondes développées précédemment pour compter le nombre moyen de nœuds explorés par chaque algorithme et chaque heuristique. Comme précédemment, indiquez les résultats dans un commentaire d’en-tête de votre classe `PlanningProblemWithCost`.
