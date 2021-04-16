Normalement si votre mac est à jour vous devriez déjà avoir git d'installé.

Sous Rstudio, aller dans l'onglet "Terminal" (en bas à gauche) et taper la commande suivante

```
which git
```

Cette commande devrait vous indiquer où est installé git, normalement un résultat de ce type :

```
> /usr/bin/git
```

Il ne reste plus qu'à indiquer à RStudio où est installé git : *Tools -> Global Options -> Git/SVN*.

Si dans la case *Git executable* il est indiqué *(none)* (ou *(Not Found)*), cliquer sur *Browse* et sélectionner le fichier git indiqué par la commande `which git`.

NB : si vous avez du mal à retrouver, ne pas hésiter à faire un clique droit sur le finder (icône dans la barre des tâches), "Aller au dossier", vous indiquer `/usr/bin`, clique-droit sur le dossier, "créer un alias" que vous mettez par exemple dans le bureau pour facilement retrouver le dossier depuis RStudio.

Normalement vous devriez maintenant pouvoir utiliser git depuis R, au moins faire File > New Project > Version control.

Il faut maintenant configurer git avec ses identifiants : 

1. Configurer son nom d'utilisateur : 
```
$ git config --global user.name "AQLT"
```
(Ne pas copier le "$")  
On peut vérifier que ça a bien marché : 
```
$ git config --global user.name
> AQLT
```
2. Configurer maintenant son adresse email : 
```
$ git config --global user.email "your_email@example.com"
```
4. Pour éviter d'avoir à tout le temps taper son mot de passe on va aussi générer une clef SSH que l'on va ajouter à son compte GitHub : dans RStudio, *Tools -> Global Options -> Git/SVN* -> *Create RSA Key*. Laisser RStudio le créer à l'endroit par défaut avec son nom par défaut. Ensuite, au même endroit cliquer sur *View public key* et copier le contenu, aller sur son compte GitHub, sur les [paramètres](https://github.com/settings/profile), ensuite [clef SSH](https://github.com/settings/ssh), ajouter une clef SSH et coller le contenu.  
Cette étape n'est à faire qu'une fois.

Je ne me souviens plus si cette partie est utile : pour vérifier que la configuration marche bien vous pouvez taper le code suivant (sans les premier `$`) (les réponses devraient être différentes): 
```
$ eval $(ssh-agent -s)
> Agent pid 7460
$ ssh-add CHEMINE_VERS_CLEF_RSA_DE_RSTUDIO
> Identity added: W:/Bureau/ssh/id_rsa (W:/Bureau/ssh/id_rsa)
$ ssh -T git@github.com
> Hi AQLT! You've successfully authenticated, but GitHub does not provide shell access.
```
