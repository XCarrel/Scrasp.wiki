# Paramètres optionnels

Avec la déclaration `public void getSomething (string name, int level)` on est obligé de spécifier les deux paramètres `name` et `level` lors de l'appel.

Si on veut permettre de se passer de level par exemple on a deux possibilités:

1. Surcharger getSomething en la déclarant deux fois: `public void getSomething (string name, int level)` et `public void getSomething (string name)`

1. Rendre level optionnel avec `public void getSomething (string name, int level=0)`. On pourra alors faire l'appel `object.getSomething("mystuff")`, level vaudra 0 à l'intérieur de la méthode.

Dans ce cas de figure, on risque de se retrouver face à une situation ambiguë: que faire de l'appel `object.getSomething("mystuff", 1)` si la définition de la méthode est `public void getSomething (string name, int level=0, int category=0)` ? La valeur 1 est-elle celle de `level` ou de `category` ?
On lève l'ambiguïté en nommant le paramètre lors de l'appel: `object.getSomething("mystuff", level: 1)`

# Nullable

Les types "nullable" sont des instances du générique `Nullable<T>`. On les déclare généralement avec le raccourci `?`, par exemple `int? myvar`. Cela signifie que la variable myvar peut prendre une valeur entière normale OU la valeur `null`.
On peut ensuite tester si la valeur est définie `if (myvar.HasValue)` ou récupérer sa valeur `myvar.Value`. Lire la valeur si celle-ci n'existe pas lèvera une exception. On peut simplifier le code au moyen de `myvar.GetValueOrDefault()`
 