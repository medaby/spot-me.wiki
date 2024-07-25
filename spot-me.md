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
| Image | Text | 41 | Non | qsdqsdqs-qsdqsdqs-qsdqsdqs-qsdqsd.png
| **Latitude** | Décimal | 9,6 | Oui | 48.862725
| **Longitude** | Décimal | 9,6 | Oui | 2.287592


#### Entité: catégorie

| Attribut | type | longueur/précision | Obligatoire | Exemple 
|---|---|---|---|---|
| **Nom** | Text | 100 | Oui | Restaurant, Bar, Hôtel

### Modèle Conceptuel des Données (MCD)
![352103326-377bbdf4-021e-40b5-b9eb-4a9ecc96e52c](https://github.com/user-attachments/assets/71c206aa-93cf-477a-b226-c15859df0c9c)


### Modèle Logique des Données Relationnel (MLD-R)

![352103364-cae7c625-f47d-497a-a8d9-c65cd1cfa663-2](https://github.com/user-attachments/assets/4f327d5a-f6eb-4c5f-97d6-d53f82017d16)


### Modèle Physique des Données Relationnel (MLD-R)
```sql

CREATE TABLE t_categories (
   category_name VARCHAR(100),
   CONSTRAINT t_categories_pkey PRIMARY KEY (category_name)
);

CREATE TABLE t_spot(
   spot_name  VARCHAR(200) NOT NULL,
   spot_lat   DECIMAL(9,6) NOT NULL,
   spot_lng   DECIMAL(9,6) NOT NULL,
   spot_desc  VARCHAR(2000),
   spot_img   VARCHAR(41),
   category_name   VARCHAR(41),
   CONSTRAINT t_spots_PK PRIMARY KEY (spot_name, spot_lat, spot_lng),
   CONSTRAINT t_spots_categories_FK FOREIGN KEY (category_name) REFERENCES t_categories(category_name)
);



```

## Implémentation de la base de données 

### Script DDL de mise en place de la base de données


```sql

DROP TABLE IF EXISTS t_spots;
DROP TABLE IF EXISTS t_categories;

CREATE TABLE t_categories (
   id_category INT GENERATED ALWAYS AS IDENTITY,
   category_name VARCHAR(100) NOT NULL,
   CONSTRAINT t_categories_PK PRIMARY KEY (id_category),
   CONSTRAINT t_categories_UK UNIQUE (category_name)
);

CREATE TABLE t_spots (
	id_spot INT GENERATED ALWAYS AS IDENTITY,
	spot_name VARCHAR(200) NOT NULL,
	spot_lat DECIMAL(9,6) NOT NULL,
	spot_lng DECIMAL(9,6) NOT NULL,
	spot_desc VARCHAR(2000),
	spot_img VARCHAR(41),
	spot_category_id INT,
	CONSTRAINT t_spots_PK PRIMARY KEY (id_spot),
	CONSTRAINT t_spots_UK UNIQUE (spot_name, spot_lat, spot_lng),
	CONSTRAINT t_spots_categories_FK 
		FOREIGN KEY (spot_category_id) 
		REFERENCES t_categories(id_category) 
);
```