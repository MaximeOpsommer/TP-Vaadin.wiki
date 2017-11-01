### Pour tous les Layouts :

**Rendre visible ou non un layout:**
`this.setVisible(BOOLOEAN);`

### Le FormLayout :

Pour ce TP, il est constitué d'un binder et d'un UI.

**Mettre la taille en undefined:**
`this.setSizeUndefined();`

**Ajouter des composants :** 
`this.addComponents(MonTextFieldNom, MonTextFieldPrenom, MonDateFieldAnniversaire, MonLayoutMesBoutons);`

**Constructeur recommandé d'un FormLayout :**
***
` public CustomerForm(MyUI myUI) {`
***
1. Assigner son UI
***
2. Mettre sa taille en indéfini
***
3. Créer et ajouter ses Layouts et Composants
***
` binder.bindInstanceFields(this);`
***
4. Ajouter les évènements
***
`}`


### Le HorizontalLayout :

Utile pour mettre par exemple deux bouttons l'un a coté de l'autre. 
`HorizontalLayout MonLayoutMesBoutons= new HorizontalLayout(MonPremierBouton, MonDeuxiemeBouton);`

### Le VerticalLayout :

Utile pour mettre par exemple tout ce dont vous avez besoin dans le UI.
`final VerticalLayout layout = new VerticalLayout();`