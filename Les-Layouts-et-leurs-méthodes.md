### Le FormLayout :

Pour ce TP, il est constitué d'un binder et d'un UI.

**Mettre la taille en undefined:**
`this.setSizeUndefined();`

**Ajouter des composants :** 
`this.addComponents(MonTextFieldNom, MonTextFieldPrenom, MonDateFieldAnniversaire, MonLayoutMesBoutons);`

**Constructeur recommander d'un FormLayout :**
***
` public CustomerForm(MyUI myUI) {`
***
1. Assigné son UI
***
2. Mettre sa taille en indéfini
***
3. Créer et ajouter c'est Layouts et Composants
***
` binder.bindInstanceFields(this);`
***
4. Ajouter les évènements
***
`}`


### Le HorizontalLayout :

Utile pour mettre par exemple deux bouttons l'un a coté de l'autre. 
`HorizontalLayout MonLayoutMesBoutons= new HorizontalLayout(MonPremierBouton, MonDeuxiemeBouton);`