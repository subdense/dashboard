# Marne La Vallée Study 

Projet d'initiation à la recherche dans le cadre du cycle ingénieur de Géodata Paris sur la cartographie du changement sur Marne la vallée de 1945 (environ) à nos jours.
Le but est d'étudier des changements de bâtiments sur le campus Descartes de Marne-La-Vallée, en s'appuyant sur les méthodes reproductibles décrites sur ce git par des auteurs d'autres études qui ont produit des cartes de changements de bâtiments, et en les répliquant ou adaptant sur ce cas particulier. Le but est aussi de proposer une méthode elle-même reproductible et réplicable (suffisamment décrite). 

Ces méthodes consistent à partir de l'étude de photos aériennes et de l'analyse de la BD TOPO pour identifier et qualifier les changements. 
 * **Nous avons tout d'abord utilisé une méthode de comparaison de la BD Topo à différentes date**. Nous avons pour cela eu besoin d'adapter l'algorithme _matching_ utilisé pour _StrasbourgStudy_ et dont tout le fonctionnement est décrit dans le [repository "matching"](https://github.com/subdense/matching) du github subdense. Cet algorithme permet de **détecter automatiquement les bâtiments qui apparaissent ou disparaissent d'une édition à l'autre de la BD Topo** mais aussi de comparer les données disponibles dans ces différentes éditions. Sa mise en place a été adaptée depuis car ses consignes d'implémentation étaient obsolètes, notamment à cause des questions de versions de python et des différentes bibliothèques importées. <ins>Le ReadMe actuel du dossier _matching_ est normalement fonctionnel et des éléments d'ajustements sont proposés dans la suite de ce document en cas de difficultés</ins>. Cependant, la BD Topo Historique accessible sur le site [carte.gouv](https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_BD-TOPO-HISTO) ne remonte qu'en 1994.
 * **Pour pouvoir obtenir des données de changement sur une plus grande période, nous avons donc aussi utilisé un algorithme de classification d'images aériennes**. Il s'agit de l'algorithme [Flair Hub](https://github.com/subdense/dashboard/blob/master/Processes/FLAIR-HUB2BF.md) qui permet de **créer des données de changement de bâti à partir des photographies aériennes**. C'est ce même algorithme qui est décrit et utilisé dans [IasiStudy](https://github.com/subdense/dashboard/blob/master/Studies/IasiStudy.md), là aussi pour des raisons d'absence de données de type BD Topo satisfaisante. Cependant, <ins>Flair Hub ne prends en charge que des images _en couleur_ et _géoréférencées_</ins>. Cela limite donc encore une fois la date jusqu'à laquelle il est possible de remonter car nous avons utilisé les photographies disponibles sur le site [Remonter le temps](https://remonterletemps.ign.fr/telecharger/) et <ins>demande d'_orthorectifier_ certaines photos couleur à l'aide du programme [Pompei](https://github.com/ignf/pompei)</ins>. Cependant, l'installation de ce programme sur Windows, en plus d'être très lourde, a posée de _nombreux problèmes_ qui sont décrits plus bas.

## Périmètre d'étude et changements observables

* On voulait étudier la ville nouvelle de Marne-la-Vallée à l'est de Paris. Cet aménagement urbain fait suite à une politique du gouvernement français dans les années 1960 avec pour objectif de développer les banlieues pour éviter la concentration urbaine dans les grandes métropoles et notamment Paris. Cette zone étant étendue, nous avons, pour des raisons pratique (rapidité de traitement et espace de stockage), préféré nous concentrer sur une zone autour du campus Descartes de Champs-sur-Marne pour étudier la réplicabilité des processus déjà existants. Cette zone est particulièrement adaptée car elle évolue en permanence tout en ayant des zones historiques (le centre de Gournay-sur-Marne ou la Maison de l'étudiant).

* Nous voulions observer dans un premier temps l'étalement urbain qui semble très visible sur le campus avec la création de nouveaux bâtiments assez fréquemment. En faisant ceci, nous pourrions avoir la possibilité de voir la transformation de certains d'entre eux, transformation de forme mais aussi d'usage. Enfin, on pourrait montrer ces premiers résultats à des thématiciens pour concentrer nos recherches sur un changement intéressant à observer dans la zone et dont nous n'avions pas connaissance.

  
## Analyse des sources de données 

* BDTopo : La BD Topo change au fil du temps et il n’est pas toujours aisé de comparer des éditions séparées de plusieurs années. Voici des pistes pour pouvoir adapter son jeu de donnée au mieux.

  - Récupérer la bonne donnée : sur le site carte.gouv/géoplateforme ([BD Topo Historique](https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_BD-TOPO-HISTO) de même que la [BD Topo actuelle](https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_BD-TOPO).), dans la section “Téléchargements et flux”, il faut cliquer sur l'icône , sélectionner la zone voulue à l’époque voulue et au format voulu (shapefile de préférence mais cela fonctionne avec tout il me semble) et télécharger les données correspondantes.

  - Pour les éditions les plus anciennes de la BD Topo Historique, Il n’est pas toujours possible de sélectionner un département ⇒ Il faut télécharger la BD Topo sur l’ensemble du territoire (c’est assez lourd)

  - Si la zone d’étude est limitée, il est possible de découper les données de la BD Topo selon l’emprise de la zone d’étude pour limiter le volume de données traité (traitement QGIS à reprendre)

* Différentiels BDTopo : Outils qui ressemble un peu à ce que l'on fait en plus simple : donne les bâtiments qui apparaissent ou disparaissent d'une édition trimestrielle à l'autre.
   - PB : Il semble qu'elle n'existe que depuis 2025 ==> Pourra se montrer très utile pour la cartographie du changement dans le futur mais est trop récente et ne représente donc pas un grand intérêt pour nous.

* BDOrtho: Images aériennes avec une couverture tous les 5-6 ans de toute la France depuis 2000, images de résolution terrain de 20cm, orthorectifiées et géoréférencées par l'IGN. Il existe aussi une BDOrtho historique depuis 2000 qui est utilisable. On utilise l'algorithme Flair pour faire la classification du sol.

* Images aériennes et historique: Il existe des campagnes de survol de la France depuis 1919. La France entière n’est cependant pas couverte, la résolution temporelle est très inégale et les images ne sont pas orthorectifiées ni géoréférencées. Il y a donc une étape de pré-traitement pour les géoréférencer avec l'algorithme Pompei de l'IGN. De plus, on a besoin d’images en couleur (RVB) pour pouvoir les classifier car il n'existe pour l'instant pas d'algorithme à l'IGN qui fasse de la classification d'images en noir et blanc: Donc la plupart deviennent inutilisables, les images en couleur apparaissent dans les années 80. Sur le campus: a partir de 1982 on a quelques photos en couleur mais pas forcément de bonne qualité (vignettage, couleur délavée, reflet du soleil...).


* Cartes: En France, il existe de nombreuses cartes anciennes qui couvrent tout le territoire. Ces cartes peuvent être utiles notamment pour la représentation du bâtiment qui est un des élément central de ces cartes. Il s'agit alors de savoir si il est possible d'obtenir une base de données à partir de ces cartes anciennes. un travail de l'IGN à déjà été produit à ce sujet : [BDD à partir d'une carte ancienne](L2.0-3_Protocole_de_constitution_d_une_base_de_donnees_1960.pdf). Pour le moment, il est possible d'obtenir un état des lieux rapide mais peu précis avec un temps de traitement assez important et des problèmes récurrents de généralisation. 

* Population : [Insee](https://www.insee.fr/fr/information/2837787)

* Cadastre : les données de batiments dans le cadastre, on peut récupérer différentes dates

* Différentiels MNS

## Processus testés pour cette étude


## Détecter des changements de bâtiments entre différentes éditions de la BDTopo
* Difficultés :
  - Attention entre 1949 et 1994, il n'y a pas de BD Topo donc cet algorithme ne fonctionne pas à ces dates là !
  - Depuis 1994, il existe la BD Topo historique qui recense les vieilles versions.
  - L'algorithme _matching_ compare les géométries mais il est possible (voir obligatoire) de lui donner un ou plusieurs champs de rattachement entre les BD Topo de 2 années différentes. Or celles-ci ne possèdent pas nécessairement les mêmes champs attributaires. Il faut donc les adapter à la main pour les faire correspondre. Nous utilisons QGIS pour cela.
    1) Si plusieurs  champs correspondent, il n’y a pas de changement à faire il suffit de noter le nom de ce ou ces champs dans la variable _attributes_ du lanceur de l’algo.
    2) Si deux champs n’ont pas exactement le même nom (“NATURE” / “nature”, “altitude_min” / “Z_min”) mais ont des données qui sont similaires, il suffit de construire un nouveau champ (pour ne pas altérer les données de base) dans l’une des deux tables avec le nom du champ ciblé dans l’autre table. Pour cela, il faut ouvrir la calculatrice de champ, cocher “créer un nouveau champ” nommer ce champ avec le nom voulu et lui donner le type voulu (entier, réel,...). Ensuite,il faut écrire entre guillemet dans la console d’expression le champ de la table sélectionné. Ou alors, dans le menu d’expression grisé à droite, il suffit de double-cliquer sur le nom du champ voulu dans la section “Champs et Valeurs”. 
    3) S'il n'existe pas de champs identiques ou ne différant que par leur nom, il faut s'adapter. Si la comparaison souhaité est uniquement géométrique et temporelle, les valeurs des champs n'ont pas grande importance et il suffit de suivre l'étape b) pour ne faire correspondre que les noms des champs. En revanche, si l'on souhaite faire une comparaison attributaire pour gagner en profondeur d'analyse, il faut essayer de faire correspondre un maximum de champs. Ainsi, il est possible d'identifier les champs qui désignent la même chose mais pas avec les mêmes mots. Nous allons pour cela prendre l'exemple de la nature des bâtiments : sa qualification a changé au cours des éditions de la BD Topo et on passe ainsi du _TYPE_ "batiment quelconque" ou "batiment industriel ou agricole" (1994) à la _nature_ "Indifférenciée" ou "Industriel, agricole ou commercial" (2026). Bien que ces deux champs ont un nom et des valeurs différentes, ils semblent désigner la même chose et il est tentant de chercher à les comparer pour étudier le changement. Pour cela, il est possible de les faire correspondre dans QGIS. Tout d'abord, il faut réaliser l'opération décrite en **b)** pour éviter de modifier les données sources. Ensuite, sur le nouveau champ créé dans l'une des deux table ayant les valeurs du champ visé dans cette même table et le nom du champ visé dans l'autre table, on peut metrte à jour un champ dans la calculatrice de champ. Avec notre exemple, cela prendrai la forme suivante :

	```sql
	CASE 
  		WHEN "nature" IN ('batiment quelconque') THEN 'Indifférenciée'
  		WHEN "nature" IN ('batiment industriel ou agricole') THEN 'Industriel, agricole ou commercial'
  		ELSE "nature"
	END
	```
	 - On voit ainsi que nous avons dans un premier temps créé un champ _nature_ dans l'édition 1994 de la BD Topo. Ce champ est une copie du champ _TYPE_ mais possède le même nom que le champ caractérisant la nature des bâtiments dans la BD Topo de 2026. Ensuite, nous avons mis à jour ce champ pour que ses valeurs aient les mêmes noms que les valeurs du champ _nature_ dans l'édition 2026 de la BD Topo. On peut ainsi comparer les attributs des bâtiments en 1994 et en 2026 et ne pas se limiter seulement aux questions d'apparition, de disparition ou de changement de qualification dans la BD Topo
   
	**En résumé :** Les modifications attributaires dépendent de ce que vous souhaitez faire : si l'idée est seulement de porter une analyse géométrique et temporelle croisée, il suffit de trouver ou de créer 2 champs avec le même nom, peu importe leur valeur, puis de renseigner ce nom dans la variable _attributes_ de la ligne de lancement de l’algo. En revanche, si le but est de mener une analyse qui porte aussi sur les attributs de ces champs, cela est tout à fait possible mais il faut s'assurer et souvent faire en sorte que les attributs comparés peuvent bien être comparés.
 
* Mise en place de l'algorithme :
  - cloner le git [matching](https://github.com/subdense/matching) sur son appareil.

  - Pour lancer l’algorithme, il faut suivre le ReadMe mais cela ne se passe pas de la même façon selon l’environnement utilisé : 
    1) Windows : pour l’instant, passer par la _Powershell_ Windows ne fonctionne pas. Il faut donc installer _GitBash_ et lancer les lignes de codes indiquées depuis l’invite GitBash. Il est aussi possible d’utiliser une machine virtuelle sous Linux, ce qui est plus lourd mais cause moins de problèmes.
    2) Linux : je n’ai pas essayé mais cela ne semble pas poser de problèmes
       
  - Attention : il ne faut de plus pas oublier de mettre les données voulues dans la ligne de commande (changer les chemins d’accès des _layer 1_ et _2_). De plus, la BD Topo n’est pas toujours rétrocompatible : la qualification des données change et les champs attributaires ne correspondent pas toujours d’une édition à l’autre. Il faut donc bien penser à modifier la section _attributes_ et il faut parfois créer/modifier des champs dans la BD Topo pour forcer la correspondance entre éditions (Voir **b)** et **c)** de la section Difficultés).
Il faut enfin penser à changer la mémoire attribuée au traitement des données pour l’adapter à la taille du jeu de donnée traité (4G, 16G, ...)


## Reconstruire les bâtiments à partir d'images aériennes RVB géoréférencées

Objectif : Utiliser des images aériennes géoréférencées (orthophotos) pour remplacer le manque, l'absence ou l'incomplétude de données dans les bases de données (BDTopo en France). Cette reconstruction des bâtiments se fait en 5 étapes:

0. Analyse de la qualité des images aériennes
1. Classification avec Flair-hub
2. Création d'un masque binaire
3. Segmentation pour vectoriser les bâtiments
4. simplification de polygones et généralisation
5. corrections manuelles par photo-interprétation et évaluation des résultats


### 0. Analyse de la qualité des images aériennes
Cette étape consiste à aller chercher quelles images on a en entrée, quelle sont leurs résolutions (spectrale, spatiale), quel est le type de photos et quelle est sa projection ? Ce sont des informations importantes pour la visualisation.
L'algorithme Flair nécessite des images aériennes en couleur RVB et avec une très haute résolution de 20cm. L'algorithme fonctionnera avec de moins bonnes résolutions mais le résultat final sera moins précis.
	
Pour la BDOrtho actuelle (décembre 2026), il faut aller la chercher sur [cartes.gouv](https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_BD-ORTHO) sur le département voulu avec le format .jp2. Il faut obligatoirement télécharger tous les fichiers 7z proposés puis les extraire avec 7-zip File Manager. On obtient des données au format .jp2 (raster) mais on ne va garder que les bonnes tuiles via QGIS. Une fois trouvées, on les fusionne et on obtient notre image finale.
	
Pour les images aériennes historique, on les trouve sur [Remonter le temps](https://remonterletemps.ign.fr/telecharger/) et sélectionner la mission correspondante. La méthode est décrite dans la partie "géoréférencer des images aériennes historiques avec Pompei".

Remarque: Toutes les étapes suivantes sont inscrites dans [FLAIR-HUB2BF.md](https://github.com/subdense/dashboard/blob/master/Processes/FLAIR-HUB2BF.md)
	
### 1- Classification avec Flair-hub
J'ai suivi les indications écrites sur ce pdf (version de décembre 2026) dans Git [INSTALL-FLAIR-HUB-MODEL.pdf](https://github.com/subdense/dashboard/blob/master/Processes/INSTALL-FLAIR-HUB-MODEL.pdf) et du depôt Git de l'IGN (version de décembre 2026): [FLAIR-HUB](https://github.com/IGNF/FLAIR-HUB/)
/!\ Flairhub ne fonctionne qu'avec des images couleurs (en décembre 2026) et ne traite que des images géoréférencées ! 
	
	
Les étapes 1 à 5 sont bien décrites.
L'étape 6 nécessite le téléchargement d'un modèle de classification dans une collection de modèles déposés sur [flair-hub-models-land-cover-lc](https://huggingface.co/collections/IGNF/flair-hub-models-land-cover-lc) (lien de décembre 2026). En cliquant sur un des modèles, on peut voir quels sont ces caractéristiques.
Une fois téléchargé, on le met dans "FLAIR-HUB/models"
Ensuite, on peut mettre notre image dans un dossier data "FLAIR-HUB/data"
/!\ Il est important d'avoir une image géoréférencée en entrée: parfois un .tfw est fourni avec, il contient le géoréférencement donc il faut le prendre aussi
	
L'étape 7 explique tous les paramètres modifiables dans "FLAIR-HUB/configs/config_zonal_detection.yaml" mais nous on va s'intéresser que à quelques uns:
	- On modifie "output_path" et "output_name" pour mettre les chemins vers le dossier et le fichier de sortie
	- On modifie "model_weights" en mettant le lien vers le modèle de classification
	- Dans "use_gpu" mettre True si torch est installé pour que l'algorithme tourne plus vite
	- Dans le bloc "Model Framework", on doit avoir uniquement "monotemp_arch: swin_small_patch4_window7_224-upernet" et "multitemp_model_ref_date: 05-15"
	- On met True pour "AERIAL_RGBI" et False pour tous les autres car notre image est RGBI.
	- Ensuite on modifie les paramètres "channels", "mean" et "std" selon les configurations du modèle de classification choisi.
	- Enfin on met "save_predictions" à True pour avoir le résultat de la classification à la fin.
Une fois que tous ses changements sont faits, on lance la commande "flairhub_zonal --config configs\config_zonal_detection.yaml”.
Le résultat est une image au format .tif qu'on peut visualiser dans QGIS.
	
* Indications pour relancer flairhub une 2ème fois :
	- ouvrir anaconda prompt
	- aller dans le git déjà cloné : "cd D:\chemin\accès\FLAIR-HUB" 
	- modifier les paramètres dans le .yaml : "FLAIR-HUB/configs/config_zonal_detection.yaml"
	- activer flairhub : "conda activate flairhub"
	- lancer la classification : "flairhub_zonal --config configs\config_zonal_detection.yaml" 
	
	
### 2- Binarisation
L'objectif est de sélectionner uniquement les bâtiments dans la classification (l'image .tif): mettre la valeur à 1 pour les bâtiments et 0 pour le reste.
J'ai suivi ce processus : [ComputeBuildingBinarization.md](https://github.com/subdense/dashboard/blob/master/Processes/ComputeBuildingBinarization.md) qui explique très efficacement le méthode.
/!\ Simplement il faut changer la version de QGIS si besoin dans le chemin du script
	
### 3- Vectorisation
L'objectif est d'extraire les bâtiments du raster binaire et de les vectoriser (un bâtiment devient un objet).
J'ai suivi ce processus : [ComputeBuildingSegmentation.md](https://github.com/subdense/dashboard/blob/master/Processes/ComputeBuildingSegmentation.md) qui est clair également: il suffit de lancer le script python qui est indiqué dans le .md et de la lancer en modifiant les paramètres d'entrer et de sortie.
	
### 4- Généralisation
On va généraliser en filtrant les petits bâtiments (moins de 10m²) et en utilisant l'algorithme de Douglas-Peucker pour simplifier la géométrie des bâtiments. 
J'ai suivi ce processus : [GeneralizationBuildingFootprins.md](https://github.com/subdense/dashboard/blob/master/Processes/GeneralizationBuildingFootprins.md)
Le filtrage est exécuté dans QGIS avec la "sélection par attribut" sur la surface.
Après avoir enregistré les entités sélectionnées, on exécute le script python fourni.
	
Cette dernière étape permet d'avoir les bâtiments de la zone voulue.


## Orthorectification et géoréférencement d'images aériennes anciennes avec Pompei

Objectif: Orthorectifier des images aériennes historiques et les géoréférencer afin qu'elles soient utilisables par des algorithmes comme Flair par exemple.
Pour exécuter ce programme, j'ai suivi ce dépôt GIT [Pompei](https://github.com/ignf/pompei) avec le pdf qui lui est associé [documentation_pompei.pdf](https://github.com/IGNF/Pompei/blob/main/documentation/Pompei.pdf). /!\La sélection des images anciennes se fait avec Pompei car il faut les missions entières. Il n'est pas nécessaire de choisir les images en avance.

### Installation
Elle est décrite pour plusieurs plateformes ce qui est pratique. Cependant pour Windows, le détail de l'installation de wsl n'est pas précisé.
/!\L'algorithme nécessite plusieurs Go d'espace libre pour stocker les résultats (orthophotos et MNS).

Dans une invite de commande:
- on vérifie que wsl est installé : “wsl -l -v” et on installe docker desktop si besoin.
- On installe Ubuntu: “wsl --install -d Ubuntu” avec un identifiant et mot de passe choisis.
- On ouvre Docker Desktop puis dans paramètres/WSL integration on autorise et on choisit Ubuntu.
- Ensuite on se positionne dans ubuntu: pour ouvrir ubuntu depuis le terminal: “wsl -d Ubuntu” puis “$ cd ~”.
- On clone le git de pompei dans ubuntu puis on se place dedans “~$ cd ~/pompei”.
- On peut ensuite suivre les consignes écrites dans la partie Linux du README.md.
- /!\ Si on a un problème avec mamba, c’est que la nouvelle version n’est pas utilisée, on lance la commande “sed -i 's|RUN mamba init bash|RUN mamba shell init --shell bash --root-prefix /home/pompei/conda|' dockerfile” et on relance.

### Récupération des images aériennes depuis Remonter le Temps
- Pour obtenir toutes les missions on lance la commande:  “python scripts/get_data.py --outdir footprints”.
- Dans QGIS, on ouvre le fichier footprints.geojson et on sélectionne l’identifiant de la mission voulue contenue dans “dataset_identifier”.
- On télécharge le plan de vol (obligatoire) : python scripts/get_flight_plan.py --footprints_file chantiers/footprints.geojson --id "ID_CHANTIER_A_CHANGER" --outdir chantiers/essai.
- On obtient un images.geojson qu’on ouvre dans QGIS et on sélectionne les images sur la zone voulue qu’on enregistre comme “chantiers/essai/selection.shp”.
- on récupère ensuite les images avec : “python scripts/get_images.py --selection chantiers/essai/selection.shp --id ID_CHANTIER_A_CHANGER --outdir chantiers/essai --epsg 2154”

### Lancement de l'algorithme
- Avant de lancer, il faut créer une clé API, pour cela, on créé un compte sur OpenTopography.org puis on demande une clé API dans notre espace personnel.
- on lance “read -rsp "Clé OpenTopography : " K; echo” avec la clé puis “printf 'OpenTopo_key=%s\n' "$K" > scripts/api_key.env; unset K”
- on lance obligatoirement: “sh visualize_flight_plan.sh travail/essai/ta.xml 0”
- puis on lance pompei: “sh pompei.sh travail/essai3/ta.xml 8 1 0 0 wms a 0 1 0 12 0” avec les paramètres indiqués dans le pdf.

Je n'ai pas réussi à faire fonctionner l'algorithme pour deux raisons: le manque de place qui arrétait l'algorithme au milieu et le élange dans les emplacements de stockage des données: Qu'est ce qui est sur le C:, sur le D:, sur Ubuntu ? C'était pas clair et demandait de naviguer via le terminal pour retrouver un fichier



# jeux produits, descriptif projet QGIS  

![Cartographie du changement sur la cité Descartes (1994-2026)](https://github.com/subdense/dashboard/blob/master/Data/CartoChangement_1994-2026.png)
   (Cette carte correspond aux changements entre 1994 et 2026)
![Cartographie du changement sur la cité Descartes (2003-2026)](https://github.com/subdense/dashboard/blob/master/Data/CartoChangement_2003-2026.png)
