### Pour tous les Layouts :

**Rendre visible ou non un layout:**
* `MonLayout.setVisible(BOOLOEAN);`

**Ajouter des composants :** 
* `MonLayout.addComponents(MonTextFieldNom, MonTextFieldPrenom, MonDateFieldAnniversaire, MonLayoutMesBoutons);`

**Gérer le ratio de visibilité des composants :**
* `MonLayout.setExpandRatio(MonComposant, 1); // MonComposant prendra toute la place`

**Plus d'infos sur les layouts :**
* https://vaadin.com/docs/v8/framework/layout/layout-settings.html
### Le FormLayout :

**Utilisé dans myUI:**
* `private CustomerForm form = new CustomerForm(this);`

**Mettre la taille en undefined:**
* `this.setSizeUndefined();`

**Constructeur recommandé d'un FormLayout :**

* ` public CustomerForm(MyUI myUI) {`
* Assigner son UI
* Mettre sa taille en indéfini
* Créer et ajouter ses Layouts et Composants
* ` binder.bindInstanceFields(this);`
* Ajouter les évènements
* `}`

### Le HorizontalLayout :

Utile pour mettre par exemple deux bouttons l'un a coté de l'autre. 
* `HorizontalLayout MonLayoutMesBoutons= new HorizontalLayout(MonPremierBouton, MonDeuxiemeBouton);`

### Le VerticalLayout :

Utile pour mettre par exemple tout ce dont vous avez besoin dans le UI.
* `final VerticalLayout layout = new VerticalLayout();`

### Le CssLayout :

Utile pour mettre par exemple un filtre est son bouton d'action de manière design.
* `CssLayout LayoutFilterCool = new CssLayout();`

**Mettre un style au Layout:**
* `LayoutFilterCool.setStyleName(ValoTheme.LAYOUT_COMPONENT_GROUP); // Ici le thème basic`