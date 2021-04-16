Il faut installer le package R `tinytex` et ensuite installer la distribution associée dans votre ordinateur local (étape déjà effectuée) : 
```
install.packages('tinytex')
tinytex::install_tinytex()
```

Tester les commandes suivantes : 
```
tinytex::tlmgr_install('texlive-msg-translations')
tinytex::tlmgr_update() 
```