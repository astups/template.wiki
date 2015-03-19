# Installer le template simplified_ros

Pour installer le template il suffit de faire:

```
> git clone https://github.com/astups/template.git
> cd template/simplified_ros
> mkdir build
> cd build
> cmake .. -DCMAKE_INSTALL_PREFIX=<some/path/ voir en dessous>
> make install 
```

Le chemin à donner est l'endroit dans lequel tout sera installé.

**Conseil:** il est bien de créer un dossier STAGING sur la racine de son home. Le paramètre devient donc -DCMAKE_INSTALL_PREFIX=~/STAGING