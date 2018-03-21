Les annotations permettent d'attacher des caractéristiques particulières au attributs publics d'une classe.
Les trois usages principaux sont:

- Définir le nom champ lorsque celui-ci apparaît dans une interface utilisateur
- Définir les conditions de validation lorsque celui-ci est saisi dans une interface utilisateur
- Définir l'usage fait du champ dans le modèle général

Les annotations se placent entre `[ ]` directement avant leur déclaration. Exemple:

```
public class Product
{
    [Display(Name="Product Number")]
    [Range(1000, 9999)]
    public int ProductID { get; set; }

    [Display(Name="Name")]
    [Required]
    public string ProductName { get; set; }
}
```

Plus d'information [ici](https://msdn.microsoft.com/fr-fr/library/dd901590(v=vs.95).aspx)

# Metadata

Les annotations posent un problème quand on veut les faire sur des classes générées par l'Entity Framework. En effet, elles seront écrasées si on régénère les classes suite à une modification du modèle de la base de données.

Pour résoudre ce problème, on a recours à la définition partielle de classe (voir page 'C#') et aux métadatas comme suit:

1. Référencer les namespaces:
```
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
```

2. Déclarer une classe de métadatas dans le même namespace que la classe que l'on veut annoter. Redéfinir les champ que l'on veut annoter, en gardant leur nom mais en leur donnant le type `object`:
```
namespace Models
{
    public class ProductMetadata
    {
        [Display(Name="Numéro de produit")]
        [Range(0, 5000)]
        public object ProductID;

        [Display(Name="Nom du produit")]
        [Required]
        public object ProductName;
    }
}
```

3. Lier les métadatas à la classe au moyen d'une déclaration partielle vide:
```
    [MetadataType(typeof(ProductMetadata))]
    public partial class Product
    {
    }

```

A partir de là, les helpers de la vue qui ont le mot 'For' dedans utiliseront les métadatas pour générer le html.
Exemple:
```
    <th>@Html.DisplayNameFor(model => model.ProductName)</th>
```
produira le html
```
    <th>Nom du produit</th>
```

# Validation par les annotations

Les Data Annotations permettent de définir les règles de validation à vérifier lorsqu'un attribut doit être saisi dans un champ de formulaire.

Reprenons et modifions l'exemple ci-dessus:
```
public class Product
{
    [Display(Name="Numéro de produit")]
    [Range(1000, 9999, ErrorMessage = "Le numéro de produit doit être entre 1000 et 9999")]
    public int ProductID { get; set; }

    [Display(Name="Nom de produit")]
    [Required(ErrorMessage = "Le nom de produit est obligatoire")]
    public string ProductName { get; set; }
}
```
Cet exemple illustre deux règles:
1. Le champ `ProductID` a une plage de valeurs définie
2. Le champ `ProductName` est requis

Remarquez que le message d'erreur correspondant en cas de non-conformité peut être également défini à cet endroit.

L'ensemble des attributs de validation prédéfinis se trouvent dans la liste des Data Annotations que vous trouverez [ici](https://docs.microsoft.com/fr-ch/dotnet/api/system.componentmodel.dataannotations?view=netframework-4.7.1)

# Custom Validation

Si vous ne trouvez pas la validation parfaite parmi celles qui sont prédéfinies, vous pouvez créer la vôtre!

Pour cela, vous créez une classe dérivée de `ValidationAttribute`:
```
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;

namespace Models
{
    public class MyRuleAttribute : ValidationAttribute
    {
```

Remarquez que le nom se termine par 'Attribute'. Notre attribut de validation se nommera ainsi `MyRule`.

Admettons que votre règle peut être paramétrée par un entier et un booléen. Déclarez des membres publics correspondants, ainsi qu'un constructeur permettant de les initialiser:

```
        public int intVal;
        public bool boolVal;

        public MyRuleAttribute(int i, bool b)
        {
            this.intVal = i;
            this.boolVal = b;
        }
```

Vous devez finalement définir la logique de validation en overridant la méthode `IsValid` de la classe `ValidationAttribute`. La méthode retourne `null` si la valeur donnée est correcte et un objet `ValidationResult` sinon:

```
        protected override ValidationResult IsValid(object value, ValidationContext validationContext)
        {
            bool ok = ... /* votre logique de validation va ici */ 
            if (!ok)
            {
                return new ValidationResult("Invalide");
            }
            return null;
        }
```
Attention: il est obligatoire de respecter la signature de la méthode.

Il ne vous reste plus qu'à utiliser votre validateur en annotation:
```
public class Product
{
    [Display(Name="Numéro de produit")]
    [MyRule(1, false)]
    public int ProductID { get; set; }
}
```

# Format de saisie

Les annotations permettent également au framework de générer des champs de saisie adaptés au type de donnée.

Annotons par exemple un champ de la classe `Product` comme ceci;
```
public class Product
{
    [DataType(DataType.Date)]
    public DateTime ReleaseDate { get; set; }
}
```

Un champ d'édition déclaré avec `@Html.EditorFor(model => model.ReleaseDate)` produira un champ avec un 'DatePicker' et une validation de format de date. Plus précisément, le html suivant: `<input name="ReleaseDate" class="..." data-val="true" ... type="date" ...>`