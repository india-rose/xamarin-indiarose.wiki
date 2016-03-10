# Ajouter de nouvelles ressources

Dans le dossier Resources, pour chaque langue existante, vous devez rajouter une pair (clé, valeur).

La clé doit être la forme : `ID.Ext`

**La clé doit être la même pour toutes les langues.**

# Appel au ressources existantes 
### Depuis XML

Voici la ligne à ajouter pour faire appel à une ressources : 

`Text="{Tr Ext, Uid=ID}"`

### Depuis des classes

Voici la ligne à ajouter pour faire appel à une ressources : 

`LocalizationService.GetString(ID,Ext);`

Attention à l'accès à la LocalizationService ([voir accéder à un service](https://github.com/india-rose/xamarin-indiarose/wiki/Services#utilisation-de-services-existants))