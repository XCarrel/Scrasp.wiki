# Pages de référence
* [Docs Microsoft](https://docs.microsoft.com/en-us/aspnet/core/mvc/views/razor)
* [Un bon condensé](https://reynders.co/a-really-handy-for-razor/)

# Layout et sections

Le fichier `_ViewStart.cshtml` est le point d'entrée.

Dans un projet généré par défaut, cette vue inclus `~/Views/Shared/_Layout.cshtml`, qui contient le layout global du site. Ce dernier fait appel - entre autres à `@RenderBody()` qui inclus la vue elle-même et à `@RenderSection("mysection")`.
Une section qui doit être rendue dans le layout est déclarée dans la vue avec
```
@section mysection {
    <p>A specific section</p>
}
```

[Plus d'info dans cet article](https://weblogs.asp.net/scottgu/asp-net-mvc-3-layouts-and-sections-with-razor)

# Sous-vues

Il n'est pas rare que des pages différentes contiennent des ensembles de données similaires. Par exemple dans une gestion de bibliothèque, une page de gestion de stock contiendra une liste de livres (tous les livres) et la page d'une personne aussi (ceux qu'elle a empruntés). Il est donc judicieux de ne définir qu'une seule fois la présentation d'une liste de livres et de l'utiliser dans deux vues différentes.

Avec Razor, cela se fait au moyen de 'vues partielles'.

Pour créer une sous-vue - par exemple - de produits:
1. Clic droit sur le dossier des vues concernant les produits -> Ajouter une vue
2. Choisir un modèle de liste, Produit comme modèle et cocher l'option 'vue partielle'

On constate que la vue générée a `@model IEnumerable<Models.Poduct>` pour modèle, donc un collection d'objets Product.

Pour inclure cette sous-vue - par exemple - dans la vue `Stock.cshtml` qui a la classe Stock comme modèle (cette dernière ayant un attribut de navigation Products qui contient une liste de produits):
```
      @model Models.Stock

      ...

      <h4>Produits (sous-vue)</h4>
      @Html.Partial("ProductList.cshtml",Model.Products)
```

Ce code sous-entend que la vue `ProductList.cshtml` se trouve dans le même dossier que `Stock.cshtml`. Ce n'est pas très bon car notre sous-vue s'occupe de produits, indépendamment du stock. On préfèrera donc la mettre dans le dossier `Products` avec les autres vues traitant de produits. On doit alors la référencer plus précisément à l'usage, avec: `@Html.Partial("~/Views/Products/ProductList.cshtml",Model.Products)`

