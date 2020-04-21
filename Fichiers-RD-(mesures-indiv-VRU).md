# Format des fichiers RD
1ere ligne : Horodate en clair   
2eme ligne Horodate au format unix (nombre de secondes depuis 01/01/1970)   
A partir de la 3eme ligne : Index station sur 4 caractères, état station 1 caractère, 1 espace, trame Hmvl,status temps reel   

trame HmVL de 11 caractères par véhicule avec   
    1 caractère  = Numéro de voie   
    4 caractères =  horodate de passage (centièmes de secondes)   
    3 caractères =  vitesse (en km/h)   
    3 caractères =  longueur (en dm)   

L’index de la station correspond à la colone B (Ix) du fichier Index_sol2.   
L’état est égal à 0 si la station a répondu en moins de 150 ms, est égal à 2 si elle n’a pas répondu, si elle a répondu en plus de 150ms, si le format de la réponse est incorrect.   
Exemple : 00900 2065806503420755071027@ correspond à la station index 9 (=M1j) qui a répondu   
Le status temps réel peut prendre les valeurs suivantes :   
	@ : Ok   
	A : absence de secteur edf   
	B : réinitialisation manuelle ou par chien de garde   
	D : terminal présent    
	H : Erreur interne    
(Ce status n’est pas toujours bien géré par les équipements )  

# Dimensionnement des fichiers Hmvl Frontaux VRU   
Nombre de stations : 200   
Nombre moyen de caractères par ligne (Identifiant de la station, 11 x Nombre de véhicules) : 50   
Taille du fichier DRnnn: 10 Ko   
Nombre de fichiers DRnnn par jour (toutes les 6 secondes) : 14 400   
Le volume de données est de l’ordre de 150 Mo/jour ce qui est compatible avec un archivage dans le cloud.   