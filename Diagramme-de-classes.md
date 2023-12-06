
![image](https://github.com/siwar142001/DEV2-2023/assets/72788299/fada6e2a-9f7c-4cd7-9154-3124b59bc25d)


Le diagramme de classes ci-dessus représente les principales entités du système de gestion de parking et leurs interactions pour le projet "Park Mètre". Ces classes encapsulent les données et les fonctionnalités essentielles nécessaires à la réalisation du système. Voici une explication détaillée de chaque classe/relation :



# Explication des relations utilisées :
## Parking - Emplacement Relationship:

### Type: 
Composition (1 à plusieurs)

### Description:
 Chaque parking peut avoir plusieurs emplacements, mais chaque emplacement appartient à un seul parking. Si le parking est supprimé, tous ses emplacements associés seront également supprimés.

## Rapport - Parking:

### Type: 
Association (plusieurs  à plusieurs)

### Description: 
Un rapport peut être lié à plusieurs parkings, mais chaque parking a au plus un rapport associé. Cela permet de générer des rapports distincts pour différents parkings. 

## Vehicule - Parking :

### Type:
 Aggregation (1)

### Description: 
Un véhicule est associé à un seul parking. Si le parking est supprimé, le véhicule peut toujours exister indépendamment. La suppression du parking ne nécessite pas la suppression du véhicule.

## Emplacement - Emplacement_voiture : 

### Type:
Généralisation (héritage) 

### Description: 
la class Emplacement_voiture est une classe fille qui hérite de la class Emplacement 

## Emplacement - Emplacement_moto : 

### Type:
Généralisation (héritage) 

### Description: 
la class Emplacement_moto est une classe fille qui hérite de la class Emplacement 


# Explication des classes utilisées : 

## 1. Class Parking

### Attributs :

* capacité: Indique le nombre total de places disponibles dans le parking.

* taux d’occupation: Représente le pourcentage d'emplacements occupés dans le parking.


### Méthodes :

* consulter_disponibilités(): Permet de vérifier la disponibilité des places de parking dans le parking.

* réserver_place(): Gère le processus de réservation d'une place de parking.

* effectuer_payement(): Gère le processus de paiement pour la location d'une place de parking.

* Calculer_tarif(): gère la tarification de la location d'une place de parking.

## 2. Class Vehicule

### Attributs :

* immatriculations: Représente l'immatriculation du véhicule.

* type de vehicule: Indique le type de véhicule (voiture, moto, bateau, remorque, etc.).

### Méthodes :

* enregister_date_entrée(): Enregistre l'entrée d'un véhicule dans le parking.

* enregister_date_sorti(): Enregistre la sortie d'un véhicule du parking.

## 3. Class Rapport

### Attributs :

* date: Indique la date à laquelle le rapport est généré.

* données: Contient les informations nécessaires pour générer le rapport.

### Méthodes :

* générer_rapport(): Génère un rapport en fonction des données actuelles du système.

* consulter_rapport(): Permet de consulter les rapports générés précédemment.


## 4. Class Emplacement
### Attributs :

* numéro de place: Identifie de manière unique chaque emplacement de parking.

* disponibilité: Un attribut de type booléen indiquant si l'emplacement est disponible ou non.

### Méthodes :

* occuper_place(): Marque l'emplacement comme occupé.

* libérer_place(): Libère l'emplacement, le rendant disponible.

## 4. Class Emplacement_voiture 
### Attributs :
* type d’emplacement: Spécifie le type de l'emplacement (handicapé ou non handicapé).

## 5. Class Emplacement_Moto









