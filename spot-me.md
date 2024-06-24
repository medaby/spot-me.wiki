Le chef d'oeuvre n'est pas un concours de start-up
pas une innovation,
pas non plus un produit fini,
pas même un MVP
c'est un prototype.

# Projet Spot-me

le projet spot me permet de géolocaliser des événements, des bon plans, des bonnes tables pour les partager avec une communauté.
L'application s'adresse au grand public et qui utilisera majoritairement son téléphone portable.
Cependant l'application sera utilisable avec un ordinateur de bureau.

## principales fonctionnalités : 
- créer un compte (utilisateur non enregistrer: pour créer un compte il faut être visiteur)
- s'authentifier (utilisateur enregistré)
- modifier son mot de passe (spoter)
- Ajouter des spots (spoter)
- Modifier des spots (spoter)
- supprimer des spots (spoter)
- accéder aux spots des autres utilisateurs (Tous le monde)
- Ajouter des spots en favoris (spoter)
- retrouver ses spots favoris (spoter)
- consulter ces propres spots

## Acteur du projet (rôles)
- visiteur (utilisateur non enregistré): un futur utilisateur qui n'a pas encore créé de compte
- Anonyme (utilisateur enregistrer): un utilisateur enregistrer qui n'est pas authentifier
- spoter (enregistré): utilisateur qui est authentifié et qui partage ces spots (membre actif de l'application)


## Divers
- Persona: utilisateur idéal avec son identité, culture, objectifs et frustrations
- Benchmark, SWOT, MOSCOW
- Gestion de projet
- A partir du moment où des fonctionnalités sont spécifiés (détaillées): maquettage, charte graphic (couler, iconographie, polices)


## Conception et modélisation de la base de données

### Dictionnaire de données

#### Entité: spot

| Attribut | type | longueur/précision | Obligatoire | Exemple 
|---|---|---|---|---|
| **Nom** | Text | 200 | Oui | Bowling des dunes
| Description | Text|2000|Non| Un super bowling en famille
| Image | Text | 60 | Non | qsdqsdqs-qsdqsdqs-qsdqsdqs-qsdqsd.png
| **Latitude** | Décimal | 9,6 | Oui | 48.862725
| **Longitude** | Décimal | 9,6 | Oui | 2.287592

### Modèle Conceptuel des Données (MCD)
https://cdn.discordapp.com/attachments/1184212477119041556/1254785625257939014/MLD_spot.PNG?ex=667ac1ad&is=6679702d&hm=2cbdd11078a453d656605d56e8b32eacf031248a227cd8ea105606cd86de562f&

### Modèle Logique des Données Relationnel (MLD-R)
https://cdn.discordapp.com/attachments/1184212477119041556/1254785625534500976/EA_spot.PNG?ex=667ac1ad&is=6679702d&hm=15b11e410f29e09c9e23bd380e71939e0836886b1171e18368f0fe8243c78b37&

