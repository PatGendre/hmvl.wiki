Il faut arriver à définir des règles pour définir quelles sont les données valides, càd que l'on peut utiliser pour faire des analyses sur des mesures individuelles, ou pour les agréger en données 1', 6' ou horaires. 
On pourrait imaginer de "repêcher" certaines données invalides en reconstituant des mesures manquantes, mais cela ne sera pas facile et au mieux sera fait dans un 2ème temps.

A partir de premiers tests sur les données, dans postgres ou [dans ce notebook](http://localhost:8888/notebooks/essais-pandas-hmvl.ipynb).
Les données sont considérées comme invalides lorsque:
- le status est 2
- la voie est NULL
Pour les mesures proprement dites, on élimine:
- la vitesse > 280 km/h
- la longueur > 25m