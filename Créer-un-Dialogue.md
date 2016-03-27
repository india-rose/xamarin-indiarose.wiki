Un nouveau dialogue a besoin de plusieurs éléments : 
+ un ViewModel
+ une View par OS cible (Android, Windows, iOS)

# Créer le ViewModel

Dans la partie Common.IndiaRose.Business, dans le dossier ViewModels, il faut créer une nouvelle classe qui hérite de AbstractViewModel ou l'un de ses descendants

Il faut ensuite l'enregistrer dans la classe ViewModelsLocaltor.cs (se trouvant dans le même dossier).

Dans la méthode `Initialize`, il faut ajouter le ligne :
```csharp
container.RegisterFactory(x => new MonViewModel());
```

Ensuite il faut créer une propriété qui retournera l'instance créée précédemment.

La propriété a ce modèle :

```csharp
public ClasseMonViewModel NomViewModel
{
  get { return _container.Resolve<ClasseMonViewModel>(); }
}
```

Il faut ensuite créer une constante qui désignera la Vue. Pour cela il faut ajouter dans Dialog.cs une ligne de cette forme : 
```csharp
public const string CONST_VIEW ="Chaine_Unique_Désignant_La_Vue";
```

# Créer la Vue Android

Tout d'abord il faut créer une page Xml dans Android.Application.Android.Views. **(optionnel)**

Ensuite il faut faire l'activité correspondante dans Android.Application.Android.Activities qui doit hériter de `AbstractDialogFragmentBase`ou l'un de ses descendants.


Dans le Constructeur on peut lui attribuer quelques éléments de vue (les boutons ok, annuler, défaut, le titre etc)

Ensuite il faut écrire la fonction `CreateViewModel()` en lui retournant le ViewModel.

`return Container.Locator.NomViewModel;`

Ensuite il faut écrire la méthode `CreateView`. Généralement on lui donne cette forme :

`return inflate.Inflate(Resource.Layout.NomDeLeView,container,false);`

Il faut ensuite ajouter la Vue dans le ActivityDescription.json (**seulement s'il y a un XML associé**). Il faut pour cela ajouter une entrée dans le `fileDescriptions`.

L'entrée a cette forme : 

```json
{ // Description de ce qu'on ajoute
            "fragment": {
                "className": "ClasseActivité",
                "namespaceName": "NamespaceActivité"
            },
            "view": {
                "inputFile": "DossiersDeLaVue*/Vue.xml",
                "outputFile": "NomView.axml"
            }
        }
}
```

Attention le `NomView` doit correspondre avec celui qu'on a rentré dans l'Activité et il faut mettre toutes l'arborescence des dossiers dans `DossiersDeLaVue`

Enfin, il faut modifier le fichier IndiaRoseApplication.cs pour y ajouter une ligne dans le Dictionnaire dialogs. La ligne a la forme suivante :
```csharp
{Dialogs.CONST_VIEW, typeof(ClasseActivité)}
```

CONST_VIEW est la constante défini dans la partie ViewModel.

# Créer un Dialogue Windows

Tout d'abord il faut créer une page Xaml dans Windows8.Application.Tablet.Views. Cela vous créera la page Xaml et la classe associé.

L'élément root de la page Xaml doit être changé en `mvvm:DialogPage`.

Pour rajouter le lien vers le ViewModel il faut ajouter à l'élément DialogPage la ligne :

`DataContext="{Binding Source{StaticResource Locator}, Path=MonViewModel}"`

Ensuite dans la classe, au constructeur de base auto-généré il faut rajouter `: base(TailleSouhaité)` pour que le dialogue ait la taille voulu

Enfin il faut ajouter le dialogue au dictionnaire des dialogues. Pour cela il faut modifier le fichier Windows8.Application.Tablet.CompositionRoot.Boostrap.cs.

Dans le dictionnaire dialogs il faut ajouter :

```csharp
{Dialogs.CONST_VIEW, typeof(ClasseView)}
```

CONST_VIEW est la constante défini dans la partie ViewModel.

# Naviguer entre les Pages

Voir [How to use NavigationService](https://github.com/Julien-Mialon/StormXamarin/wiki/How-to-use-NavigationService#message-dialogs) de Storm par Julien Mialon