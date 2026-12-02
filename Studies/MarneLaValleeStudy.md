# Marne La Vallée Study 

Projet d'initiation à la recherche dans le cadre du cycle ingénieur de Géodata Paris sur la cartographie du changement sur Marne la vallée de 1945 (environ) à nos jours.
Analyse des changements de bâtiments sur le campus Descartes de Marne-La-Vallée à partir de l'étude de photos aériennes et de l'analyse de la BD TOPO.

# Identification de changements spécifiques 

* Construction de bâtiments lors du développement de la cité Descartes
* Transformation de bâtiments depuis 1945 qui existent encore sous une forme aujourd'hui
* Evolution de la densité urbaine : selon un découpage, des données de population ou des données sur les bâtiments et leur usage 
  
# Analyse des sources de données et outils 

* BDTopo : La BD Topo change au fil du temps et il n’est pas toujours aisé de comparer des éditions séparées de plusieurs années. Voici des pistes pour pouvoir adapter son jeu de donnée au mieux.

  Récupérer la bonne donnée : sur le site carte.gouv/géoplateforme (BD Topo Historique : https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_BD-TOPO-HISTO de même que la BD Topo actuelle : https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_BD-TOPO.), dans la section “Téléchargements et flux”, il faut cliquer sur l'icône , sélectionner la zone voulue à l’époque voulue et au format voulu (shapefile de préférence mais cela fonctionne avec tout il me semble) et télécharger les données correspondantes.

  Pour les éditions les plus anciennes de la BD Topo Historique, Il n’est pas toujours possible de sélectionner un département ⇒ Il faut télécharger la BD Topo sur l’ensemble du territoire (c’est assez lourd)

  Si la zone d’étude est limitée, il est possible de découper les données de la BD Topo selon l’emprise de la zone d’étude pour limiter le volume de données traité (traitement QGIS à reprendre)

  L'algorithme matching compare les géométries mais il est possible (voir obligatoire) de lui donner un ou plusieurs champs de rattachement entre les BD Topo de 2 années différentes. Or celles-ci ne possèdent pas nécessairement les mêmes champs attributaires. Il faut donc les adapter à la main pour les faire correspondre. Nous utilisons QGIS pour cela.
  Si deux champs correspondent, il n’y a pas de changement à faire il suffit de noter le nom de ce champs dans la variable attributes du lanceur de l’algo.
Si deux champs n’ont pas exactement le même nom (“NATURE” / “nature”, “altitude_min” / “Z_min”) mais ont des données qui ont similaires, il suffit de construire un nouveau champ (pour ne pas altérer les données de base) dans l’une des deux tables avec le nom du champ ciblé dans l’autre table. Pour cela, il faut ouvrir la calculatrice de champ, cocher “créer un nouveau champ” nommer ce champ avec le nom voulu et lui donner le type voulu (entier, réel,...). Ensuite,il faut écrire entre guillemet dans la console d’expression le champ de la table sélectionné. Ou alors, dans le menu d’expression grisé à droite, il suffit de double-cliquer sur le nom du champ voulu dans la section “Champs et Valeurs”. 
Partie la plus compliqué, à continuer.


  ( ⇒ Cette modification des champs attributaires est souvent nécessaires pour faire tourner l’algorithme mais peut se montrer très utiles pour mener une analyse plus poussée des changements qui ne se limite pas à la géométrie.)


* Différentiels BDTopo : 

* Photos aériennes, orthos photos, mosaïques : 

* Cartes  : 

* Population : https://www.insee.fr/fr/information/2837787 

# jeux produits, descriptif projet QGIS  
