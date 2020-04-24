### premiers tests
On utilise des scripts python; le code est à revoir pour que ça puisse s'importer comme un module...
Pour l'instant, copier-coller le code dans une console ipython (ou un notebook)

## 0. structure des données   
les données envoyées depuis les frontaux sont stockées dans des répertoires sur le serveur, avec l'arborescence:
mois, date (AAAA-MM-JJ), heures (HH-MM) - en général 4 par heure, rdc_0 et rdc_1 (pour les données VRU, correspondant sans doute aux 2 frontaux) et Labocom pour les données du frontal Labocom   
[Ce script](https://github.com/PatGendre/hmvl/blob/master/statsRD.py) crée un dataframe pandas avec quelques caractéristiques des fichiers d'un répertoire rdc0/1.   

On constate que:   
- il n'y a que des fichiers RD
- le fichier RD_PAS contient un nombre qui ne semble pas avoir de rapport avec le nombre de fichiers du répertoires
- les fichiers RD_100 font 80 lignes, les fichiers RD_200 font 80 lignes
- il y a des fichiers RD_187_BadIx_100/200 (qui n'ont pas le bon nb de lignes 79, 65??)
- il y a des fichiers RD_100/200.bad qui ont le bon nb de lignes
- il y a des fichiers RDxxx (sans _100 ou _200) qui ont parfois 64 lignes, parfois 2 lignes (date)
-> les explications ont été fournies par Cathy Taillandier:
- on ne traite pas les fichiers badix et .bad, ni les RDxxx, qui sont d'anciens fichiers
- 100 et 200 correspondent aux 2 frontaux
- les répertoires rdc_0 et rdc_1 sont arbitraires, ils pourraient être regroupés

## 1. élimination des doublons
Les fichiers sont envoyés 2 fois par heure, il y a en fait beaucoup de doublons envoyés successivement.
Le script 

## 2. écriture d'un fichier RD dans une base postgresql    

[Ce script](https://github.com/PatGendre/hmvl/blob/master/hmvl_RD2csv.py) écrit le contenu d'un fichier RD en base.   