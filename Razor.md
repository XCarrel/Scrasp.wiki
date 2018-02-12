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
