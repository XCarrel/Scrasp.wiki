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

Il n'est pas rare que des pages différentes contiennent des ensembles de données similaires. Prenons l'exemple d'une gestion de bibliothèque: une page de gestion de rayon contiendra une liste de livres (tous les livres du rayon) et la page d'une personne aussi (ceux qu'elle a empruntés). Il est donc judicieux de ne définir qu'une seule fois la présentation d'une liste de livres et de l'utiliser dans deux vues différentes.

Avec Razor, cela se fait au moyen de 'vues partielles'.

Pour créer une sous-vue - par exemple - de livres:
1. Clic droit sur le dossier des vues concernant les livres -> Ajouter une vue
2. Nom = 'BookList'
3. Choisir un modèle de liste, `Book` comme modèle et cocher l'option 'vue partielle'

On constate que la vue générée a `@model IEnumerable<Models.Book>` pour modèle, donc une collection d'objets Book.

Pour inclure cette sous-vue - par exemple - dans la vue `Shelf.cshtml` qui a la classe `Shelf` comme modèle (cette dernière ayant un attribut de navigation Books qui contient une liste de livres):
```
      @model Models.Shelf

      ...

      <h4>Livres (sous-vue)</h4>
      @Html.Partial("~/Views/Books/BookList.cshtml",Model.Books)
```
On relèvera le chemin d'accès à la sous-vue.

`BookList.cshtml` se doit d'être indépendante du contexte d'utilisation ('Shelf' en l'occurrence) car elle est appelée à être utilisée dans plusieurs contextes différents. On la mettra dans le dossier `Books` avec les autres vues traitant de livres. On est alors nécessaire de la référencer précisément avec son chemin d'accès complet.
