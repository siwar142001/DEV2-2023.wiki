Ce diagramme de classes fournit une vue structurée des principales entités du système et de leurs interactions. Il servira de base solide pour le développement du système de gestion de parking en assurant une modélisation claire des objets et de leurs relations.



![DiagrammeDeClassesParking](https://github.com/siwar142001/DEV2-2023/assets/72788299/71187599-696e-498c-b161-e7bd6e57a0df)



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

