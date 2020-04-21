# Format des fichiers
on suppose qu'on a:   
un répertoire labocom par jour (dans un répertoire AAAA-MM-HH)     
un fichier csv (séparateur ;) par station rgs et par sens   
Nommage du fichier jj_rgs_sens   
Apparemment le sens est toujours 1 (sans doute les stations mesurent toutes les 2 sens de circulation)   
Chaque ligne contient les colonnes HORODATE, Milli, RGS, REQUETE, DELAI, REPONSE   
RGS doit avoir la même valeur que rgs du nom de fichier   
L'horodate est une heure entre 00:00 et 23:59   
On n'utilise pas les colonnes Milli ni Délai, on ne sait pas à quoi elles servent.   
On n'utilise que les lignes qui ont comme REQUETE "MI 1"    
La REPONSE a [la même forme de trame avec nx 11 caractères que dans les fichiers RD](https://github.com/PatGendre/hmvl/wiki/Fichiers-RD-(mesures-indiv-VRU))   

## Dimensionnement des fichiers Hmvl Frontaux Labocom
Nombre de stations : 8
Nombre moyen de caractères par ligne
Taille du fichier par station 550 Ko
Nombre de fichier par jour 8
Le volume des données est de l’ordre de    4,5 Mo/jour

Les stations remontées par Labocom sont les suivantes :
	MBT Miramas (Inactive)
	MBO Fos Radar
	MBS Cantarelles
	MPG Mas Thibert
	MPF Fos Est
	MPH St Martin
	MPA St Hyppolite
	MPB Beauregard