# ViewBag

Pour passer des valeurs du contrôleur à la vue, on peut utiliser le ViewBag.

Lorsqu'on met un objet dans le ViewBag, c'est une référence à l'objet qui est stockée, pas une copie. Cela signifie qu'on peut en modifier la valeur après l'avoir mis dans le ViewBag. Ce principe n'est pas valable pour les types scalaires (int, float, string, ...).

# View Model

Le problème du ViewBag c'est qu'il est complètement dynamique. Cela a ses avantages, mais pose deux problèmes:

1. On découvre des erreurs à l'exécution (donc tard)
2. Au moment de la création de la vue, Visual Studio n'a pas connaissance des données utilisables

On contourne ces problèmes en "typant" la vue, c'est-à-dire en désignant une classe comme modèle de la vue. Exemple:
```
@model Fleet
<h1>Flotte de @Model.FleetName</h1>
<ul>
    @foreach (Car car in Model.Cars)
    {
        <li>@car</li>
    }
</ul>
```
Le contrôleur aura préparé un objet de type Fleet qu'il passe à la vue:

```
            Fleet fleet = new Fleet("MyCompany");

            // other initialization actions...

            return View(fleet);
```
