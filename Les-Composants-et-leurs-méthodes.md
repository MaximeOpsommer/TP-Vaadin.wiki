Le FormLayout (C'est la classe de CustomerForm) :

Pour ce TP, il est constitué d'un binder et d'un UI.

Mettre la taille en undefined ->
this.setSizeUndefined();

Ajouter des composants ->
this.addComponents(MonTextFieldNom, MonTextFieldPrenom, MonDateFieldAnniversaire, MonLayoutMesBoutons);

Le HorizontalLayout :

Utile pour mettre par exemple deux bouttons l'un a coté de l'autre.
HorizontalLayout MonLayoutMesBoutons= new HorizontalLayout(MonPremierBouton, MonDeuxiemeBouton);

Les TextFields :

private TextField MonTextFieldNom = new TextField("Prenom");

Les DateFields :

private DateField MonDateFieldAnniversaire = new DateField("Anniversaire");

Les Buttons :

private Button MonBouton = new Button("Mon Bouton");

Ajout d'un événement sur le bouton ->
MonBouton.addClickListener(e -> this.MaMéthode());

Ajout d'un StyleName ->
MonBouton.setStyleName(ValoTheme.BUTTON_PRIMARY); // Ici le thème de base

Ajout d'un Raccourci clavier ->
MonBouton.setClickShortcut(KeyCode.ENTER); // Ici ENTER