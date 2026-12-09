# Marne La Vallée Study 

Projet d'initiation à la recherche dans le cadre du cycle ingénieur de Géodata Paris sur la cartographie du changement sur Marne la vallée de 1945 (environ) à nos jours.
Analyse des changements de bâtiments sur le campus Descartes de Marne-La-Vallée à partir de l'étude de photos aériennes et de l'analyse de la BD TOPO.

# Identification de changements spécifiques 

* Construction de bâtiments lors du développement de la cité Descartes
* Transformation de bâtiments depuis 1945 qui existent encore sous une forme aujourd'hui
* Evolution de la densité urbaine : selon un découpage, des données de population ou des données sur les bâtiments et leur usage 
  
# Analyse des sources de données et outils 

* BDTopo : La BD Topo change au fil du temps et il n’est pas toujours aisé de comparer des éditions séparées de plusieurs années. Voici des pistes pour pouvoir adapter son jeu de donnée au mieux.

  - Récupérer la bonne donnée : sur le site carte.gouv/géoplateforme (BD Topo Historique : https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_BD-TOPO-HISTO de même que la BD Topo actuelle : https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_BD-TOPO.), dans la section “Téléchargements et flux”, il faut cliquer sur l'icône , sélectionner la zone voulue à l’époque voulue et au format voulu (shapefile de préférence mais cela fonctionne avec tout il me semble) et télécharger les données correspondantes.

  - Pour les éditions les plus anciennes de la BD Topo Historique, Il n’est pas toujours possible de sélectionner un département ⇒ Il faut télécharger la BD Topo sur l’ensemble du territoire (c’est assez lourd)

  - Si la zone d’étude est limitée, il est possible de découper les données de la BD Topo selon l’emprise de la zone d’étude pour limiter le volume de données traité (traitement QGIS à reprendre)



* Différentiels BDTopo : Outils qui ressemble un peu à ce que l'on fait en plus simple : donne les bâtiments qui apparaissent ou disparaissent d'une édition trimestrielle à l'autre.
   - PB : Il semble qu'elle n'existe que depuis 2025 ==> Pourra se montrer très utile pour la cartographie du changement dans le futur mais est trop récente et ne représente donc pas un grand intérêt pour nous.

* Photos aériennes, orthos photos, mosaïques : 

* Cartes  :

* Algorithme matching :



* Population : https://www.insee.fr/fr/information/2837787

# Outils

## Algortihme matching (BD Topo)
* Difficultés :
  - Attention entre 1949 et 1994, il n'y a pas de BD Topo donc cet algorithme ne fonctionne pas à ces dates là !
  - Depuis 1994, il existe la BD Topo historique qui recence les vieilles versions.
  - L'algorithme matching compare les géométries mais il est possible (voir obligatoire) de lui donner un ou plusieurs champs de rattachement entre les BD Topo de 2 années différentes. Or celles-ci ne possèdent pas nécessairement les mêmes champs attributaires. Il faut donc les adapter à la main pour les faire correspondre. Nous utilisons QGIS pour cela.
    1) Si deux champs correspondent, il n’y a pas de changement à faire il suffit de noter le nom de ce champs dans la variable attributes du lanceur de l’algo.
    2) Si deux champs n’ont pas exactement le même nom (“NATURE” / “nature”, “altitude_min” / “Z_min”) mais ont des données qui ont similaires, il suffit de construire un nouveau champ (pour ne pas altérer les données de base) dans l’une des deux tables avec le nom du champ ciblé dans l’autre table. Pour cela, il faut ouvrir la calculatrice de champ, cocher “créer un nouveau champ” nommer ce champ avec le nom voulu et lui donner le type voulu (entier, réel,...). Ensuite,il faut écrire entre guillemet dans la console d’expression le champ de la table sélectionné. Ou alors, dans le menu d’expression grisé à droite, il suffit de double-cliquer sur le nom du champ voulu dans la section “Champs et Valeurs”. 
    3) Partie la plus compliqué, à continuer.
   
  ( ⇒ Cette modification des champs attributaires est souvent nécessaires pour faire tourner l’algorithme mais peut se montrer très utiles pour mener une analyse plus poussée des changements qui ne se limite pas à la géométrie.)
 
* Mise en place de l'algorithme :
  - cloner le git https://github.com/subdense/matching sur son appareil.

  - Pour lancer l’algorithme, il faut suivre le ReadMe mais cela ne se passe pas de la même façon selon l’environnement utilisé : 
    1) Windows : pour l’instant, passer par la Powershell Windows ne fonctionne pas. Il faut donc installer GitBash et lancer les lignes de codes indiquées depuis l’invite GitBash. Il est aussi possible d’utiliser une machine virtuelle sous Linux, ce qui est plus lourd mais cause moins de problèmes.
    2) Linux : je n’ai pas essayé mais cela ne semble pas poser de problèmes
       
  - Attention : il ne faut de plus pas oublier de mettre les données voulues dans la ligne de commande (changer les chemins d’accès des layer 1 et 2). De plus, la BD Topo n’est pas toujours rétrocompatible : la qualification des données change et les champs attributaires ne correspondent pas toujours d’une édition à l’autre. Il faut donc bien penser à modifier la section attributes et il faut parfois créer/modifier des champs dans la BD Topo pour forcer la correspondance entre éditions (Voir b) et c) de la section Difficultés).
Il faut enfin penser à changer la mémoire attribuée au traitement des données pour l’adapter à la taille du jeu de donnée traité



# jeux produits, descriptif projet QGIS  
