# Utilisation de Services existants

De manière générale pour avoir un service existant il est nécessaire de l'appeler comme suit : 

`LazyResolver<InterfaceService>.Service`

Cependant, pour des soucis de lisibilité, **un attribut est souvent créé**.

# Créer un Service 

*Cette partie ne détaillera pas pourquoi on créé un service*

###Première étape : créer une interface

Dans Common.IndiaRose.Interfaces il faut créer une interface qui détaillera les méthodes que le service fournira.

Son nom commence par un I et termine par Service.

Par exemple pour le service qui gère les media l'interface se nommera **IMediaService**.

### Deuxième étape : implémenter le service

Vous devez créez votre service dans la bonne partie et il doit implémenter l'interface faîte dans la précédente partie et doit hériter de la bonne classe.

L'emplacement et la classe à hériter sont détaillé en bas de page

### Troisième étape : enregistrer le service

Sur chaque plateforme vous devez enregistrer votre service dans la classe Container (son emplacement est détaillé plus bas) dans la méthode Initialize.

Pour cela il faut ajouter la ligne : 
`RegisterInstance<InterfaceService>(InstanceClasseService);`


# Détail dépendant de la plateforme

|                    | Position                   | Classe à hériter       | Emplacement de Container |
|-------------       | :-------------:            | :-------------:        | :-------------: |
|**Cross-Plateforme**| Common.IndiaRose.Services  | AbstractService        | |
|**Android**         | Android.Services.Android   | AbstractAndroidService | Android.Application.Android |
|**Windows**         | Windows8.Services.Tablet   |                        | Windows8.Application.Tablet.CompositionRoot |