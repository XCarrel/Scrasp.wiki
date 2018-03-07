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

![](url('data:image/png;base64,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'))
# Déclaration partielle de classe

Une déclaration de classe peut se faire en deux fois, par deux fichiers sources différents - mais dans le même namespace. Cela est particulièrement intéressant dans le cas de classes générées automatiquement, par l'Entity Framework par exemple:

```
//------------------------------------------------------------------------------
// <auto-generated>
//     This code was generated from a template.
//
//     Manual changes to this file may cause unexpected behavior in your application.
//     Manual changes to this file will be overwritten if the code is regenerated.
// </auto-generated>
//------------------------------------------------------------------------------

namespace Models
{
    public partial class Job
    {
        public int id { get; set; }
        // ...
    }
}
```

Si on veut ajouter des attributs et/ou méthode à la classe Job pour les besoins de notre application, on le fera dans un autre fichier avec:

```
//------------------------------------------------------------------------------
// Application-specific attributes and methods

namespace Models
{
    public partial class Job
    {
        private int state;
        
        public int GetState()
        {
            return state;
        }

        public void ToggleState()
        {
            state = (state == 0 ? 1 : 0);
        }
    }
}
```

Plus d'informations: [ici](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/partial-classes-and-methods)