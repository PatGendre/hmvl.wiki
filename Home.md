# Documentation du projet Hmvl de traitement des données de trafic de la DIRMED

Ce projet est spécifique aux données de la DIRMED mais certains scripts pourraient être réutilisables par d'autres exploitants routiers, une fois consolidés.   

Le projet consiste à mettre en base de données les données individuelles de trafic afin de pouvoir les qualifier et les traiter pour des analyses.    
Les outils retenus pour le projet sont postgresql, avec l'extension timescale, pour la BD, le langage python avec sa librairie pandas pour le traitement des données.   

Ce wiki décrit:   

- les données en entrée: [fichier RD](https://github.com/PatGendre/hmvl/wiki/0a.-donn%C3%A9es-en-entr%C3%A9e-:-Fichiers-RD-(mesures-indiv-VRU)) pour les stations des voies rapides urbaines, [fichier Labocom](https://github.com/PatGendre/hmvl/wiki/0b.-donn%C3%A9es-en-entr%C3%A9e-:-fichiers-Labocom-(autres-stations)) pour les 8 stations hors VRU, l'accès à certaines documentations dont [le référentiel des stations de mesure](https://github.com/PatGendre/hmvl/blob/master/ressources/referentiel-donnees-trafic.xlsx)      
- les étapes pour [installer les outils](https://github.com/PatGendre/hmvl/wiki/1.-Installer-un-environnement-de-travail) (sur un PC ou sur un serveur)   
- comment [importer les données en base](https://github.com/PatGendre/hmvl/wiki/2.-Importer-les-donn%C3%A9es-en-base)    
- comment [accéder aux données en base](https://github.com/PatGendre/hmvl/wiki/3.-Qualifier-les-donn%C3%A9es)   
- les règles de [qualification des données](https://github.com/PatGendre/hmvl/wiki/3.-Qualifier-les-donn%C3%A9es)   
- les méthodes d'agrégation des données (à venir)   
- des outils de visualisation des données (à venir)   
