# Eager vs Lazy loading

Les entités générées par l'EF possèdent des propriétés de navigation, qui sont un moyen d'accéder aux données référencées par des clés étrangères.

Exemple: on a une base de données avec deux tables Players et Teams, avec un champ de clé étrangère Teams_id dans Players qui fait référence à une équipe dans Teams. L'EF aura généré deux classes `Team` et `Player`. Cette dernière a une propriété `Team` de type `Team`.

Lorsque l'on veut lire les données d'un joueur précis, on a deux modes lecture possibles:

1. "Lazy" : `Player myplayer = db.Player.Find(2);`
2. "Eager" : `Player myplayer = db.Player.Include(p => p.Teams_id).SingleOrDefault(p => p.id == 2)`

Les deux méthodes produiront exactement le même résultat visible lorsque l'on passera l'objet `myplayer` à la vue. Mais en termes de base de données, utilisation mémoire et timing, ce n'est pas du tout pareil!

Après avoir chargé `myplayer` en mode "Lazy", on ne sait pas quelle est son équipe. Le champ `Teams_id` contient la valeur (int) de la clé étrangère, mais la propriété de navigation `Team` est vide. Ce n'est que lorsqu'on voudra lire la propriété de navigation (dans la vue par exemple) que l'objet `Team` sera chargé depuis la base de données. On aura donc:

- Plusieurs requêtes simples envoyées à la Db
- Utilisé moins de mémoire dans le cas où on ne voudrait pas utiliser `Team`

Par contre, si on a chargé `myplayer` en mode "Eager", la requête faite à la Db contient la jointure avec la table Teams et la propriété de navigation est immédiatement chargée. On aura donc:

- Une seule requête complexe envoyée à la Db
- Utilisé de la mémoire pour l'objet `Team`, qu'on en fasse usage ou pas.