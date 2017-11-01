## Le FormLayout ### (C'est la classe de CustomerForm) ## :

Pour ce TP, il est constitué d'un binder et d'un UI.

**Mettre la taille en undefined:**
 this.setSizeUndefined();

**Ajouter des composants :** 
this.addComponents(MonTextFieldNom, MonTextFieldPrenom, MonDateFieldAnniversaire, MonLayoutMesBoutons);

### Le HorizontalLayout :

Utile pour mettre par exemple deux bouttons l'un a coté de l'autre. 
HorizontalLayout MonLayoutMesBoutons= new HorizontalLayout(MonPremierBouton, MonDeuxiemeBouton);