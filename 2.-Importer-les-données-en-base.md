### premiers tests
On utilise des scripts python; le code est à revoir pour que ça puisse s'importer comme un module...
Pour l'instant, pour exécuter un script : copier-coller le code dans une console ipython (ou un notebook)

Les données envoyées depuis les frontaux sont stockées dans des répertoires sur le serveur, avec l'arborescence:
mois, date (AAAA-MM-JJ), heures (HH-MM) - 2 ou 4 par heure, rdc_0 et rdc_1 (pour les données VRU, correspondant sans doute aux 2 frontaux) et Labocom pour les données du frontal Labocom   
[Ce script](https://github.com/PatGendre/hmvl/blob/master/statsRD.py) crée un dataframe pandas avec quelques caractéristiques des fichiers d'un répertoire rdc0/1.   
On a regardé le contenu et effectué des premiers imports en base avec les données du 2/4 (disponibles entre 10h et 18h).

Le problème principal constaté est que de nombreux fichiers ont un contenu identique.   
Compte tenu de ce problème et des objectifs de la base de données,   
on propose de faire un import chaque jour des fichiers de la veille (par exemple à 02h),
en commençant d'abord par supprimer (renommer) les fichiers en doublons.    

## 1. élimination des doublons
Les fichiers sont envoyés 2 fois par heure, il y a en fait beaucoup de doublons envoyés successivement.
[Ce script](https://github.com/PatGendre/hmvl/blob/master/duplicates.py) renomme les fichiers en doublon en ajoutant une extension .dup ou .dd (selon que le doublon a le même nom que le fichier original, ou pas).  
Pour le 2/4 de 10h à 18h, on trouve 8000 fichiers RD originaux (et 112 fichiers csv Labocom) pour 19000 fichiers en doublons, qui ne seront donc pas importés.   

Pour l'exécuter :    
`python duplicates.py nomrépertoire_aaaammjj_à_dédoublonner`    

## 2. écriture d'un fichier RD dans une base postgresql    

[La fonction hmvl2csv](https://github.com/PatGendre/hmvl/blob/master/hmvl_RD2csv.py) écrit le contenu d'un fichier RD dans un fichier csv, facile à importer ensuite dans un DataFrame pandas par exemple.    
Le fichier [hmvl2pg.py](https://github.com/PatGendre/hmvl/blob/master/jourhmvl2pg.py) contient en fait une fonction jourhmvl2pg importe un répertoire d'une journée entière en base (HHHH-MM-AA), données RD et Labocom, et qui appelle les 2 fonctions:    
- hmvl2pg importe un seul fichier RD   
- labocom2pg importe un seul fichier csv Labocom   

La commande suivante lancera l'importation en base de la journée de données du 2/4   
Attention le script sera à revoir pour prendre en compte la nouvelle organisation des données.   
`python jourhmvl2pg.py --jour "2020-04-02"`       

## 3. Lire les données en base   
Ensuite il est facile de lire les données en base depuis une console python.
[Ce notebook](https://github.com/PatGendre/hmvl/blob/master/essais-pandas-hmvl.ipynb) montre des exemples d'utilisation des données.