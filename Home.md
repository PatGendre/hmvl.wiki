# Installer un environnement de travail.

Le code des scripts est dans des fichiers ipynb exécutables sur un notebook python.
Pour installer un environnement python sur son poste, beaucoup de doc est disponible, notamment via [anaconda](https://docs.anaconda.com/anaconda/) ou [conda](https://conda.io/en/latest/).    

Etapes...   
### 1. installer conda (package manager)   
ne pas forcément installer tout anaconda. Il faut surtout pandas.  
Explications ici:   
https://conda.io/projects/conda/en/latest/user-guide/install/index.html
bash Miniconda3-latest-Linux-x86_64.sh   
For changes to take effect, close and re-open your current shell.    
`conda update conda   `   

### 2. créer un environnement pour le projet   
`conda create -n hmvl     `
`conda install -c anaconda notebook   `
Il faut ensuite installer les packages 1 à 1 selon les besoins   
Ex. pour utiliser hmvl-RD2csv.py   
conda install click   

### 3. Installer postgresql   
cf. https://www.postgresql.org/download/linux/ubuntu/   
sudo touch /etc/apt/sources.list.d/pgdg.list   
add one line: deb http://apt.postgresql.org/pub/repos/apt/ bionic-pgdg main (for ubuntu 18/04)  
`sudo apt-get update   `
`sudo apt-get install postgresql-11   `
à noter que l'install lance un service postgres, ce qu'on peut vérifier en faisant:   
`sudo service postgresql status    `
Installer pgadmin https://www.pgadmin.org/download/pgadmin-4-apt/   
`sudo apt-get install pgadmin4 `  
Installer l'extension timescale:   
https://docs.timescale.com/latest/getting-started/installation/ubuntu/installation-apt-ubuntu   
`sudo add-apt-repository ppa:timescale/timescaledb-ppa`   
`sudo apt-get update   `     
`sudo apt install timescaledb-postgresql-11   `    
`sudo timescaledb-tune   `   
`sudo service postgresql restart   `   
change pg password:    
`sudo -u postgres psql postgres   `   
`# \password postgres   `   
`Enter new password:    `   

### 4. Création d'une base de données hmvl   
Possible via l'interface graphique de pgadmin4    
ou en ligne de commandes:   
https://docs.timescale.com/latest/getting-started/setup    
Création d'un rôle (dirmed) pour écrire dans la base.   
Création d'une table avec les données individuelles lues dans les fichiers RD, et d'une table log_imports, ainsi que d'une table avec les codes des stations VRU définies dans le fichier cdSt.csv.     
    
```CREATE TABLE "hmvl"(  
    id BIGSERIAL PRIMARY KEY,  
    horodate_id TEXT,   
    hdt TIMESTAMPTZ NOT NULL,   
    station CHAR(4),  
    status CHAR(1),   
    voie CHAR(1),  
    vitesse REAL,
    longueur REAL,
    statutTR CHAR(1)  
);    
GRANT ALL ON hmvl TO dirmed;    
GRANT USAGE, SELECT ON SEQUENCE hmvl_id_seq TO dirmed;   
SELECT create_hypertable('hmvl', 'hdt');    
CREATE INDEX ON hmvl(station, hdt DESC);  
CREATE TABLE "log_imports"( fichier TEXT, horodate TIMESTAMPTZ NOT NULL, nbmes BIGINT, firstid BIGINT, lastid BIGINT);
GRANT ALL ON log_imports TO dirmed;   
CREATE TABLE "code_station"( code INT, station CHAR(3));   
GRANT ALL ON code_station TO dirmed;    
COPY code_station FROM 'cdSt.csv' CSV DELIMITER (',') HEADER;
```  
