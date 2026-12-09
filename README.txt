**README** 
Projet personnel : Taille des exploitations agricoles vaudoises
*Auteure* : Amanda Seebaluck - UNIL, GeoInfo2 semestre d'automne 2026

*Structure du répertoire :*


├── content
│   ├── apropos.md
│   ├── portfolio.md
│   │   └── ChainePretraitementsProjetPerso.model3
│   │   └── schema_ChaineDeGeotraitement
│   ├── NotebookMaitre.ipynb
│   ├── rapport_final.md


# Question de recherche
La taille des exploitations agricoles vaudoises peut-elle être prédite à partir du contexte topographique (altitude, pente) et de la proximité des centres urbains (Lausanne, Yverdon, Montreux, Nyon) ?

## Hypothèses :
H1 : La taille moyenne des exploitations diminue avec l'altitude et la pente.
H2 : La taille augmente avec la distance à la ville la plus proche (moins de pression urbaine).

## Variables et type de problème
Variable à expliquer :
classe_taille : classement des exploitations en petite / moyenne / grande, 3 communes sans données SAU et 1 commune sans SAU sont exclues et notée "sans données".

Variables explicatives :
alt_mean : altitude moyenne de la commune
pente_mean : pente moyenne de la commune
dist_lausanne, dist_yverdon, dist_montreux, dist_nyon : distance du centroïde communale à la ville la plus denses du canton de Vaud.

Limite :
Les variables topographiques sont des moyennes sur l'ensemble du territoire communal (forêts et zones non agricoles comprises), faute de parcelles agricoles géoréférencées dans les données disponibles.
Concernant les distances : les 4 distances étant corrélées, on retient la distance à la ville la plus proche, plus informative et évitant la redondance

# Sources

##COMMUNES
Nom : swissBOUNDARIES3d 
Fournisseur : swisstopo
URL: https://www.swisstopo.admin.ch/fr/modele-du-territoire-swissboundaries3d#swissBOUNDARIES3D---Download
Date du téléchargement : 23.10.2026 
Nom de la couche de données : tlm_hoheitsgebiet  
Type : vecteur polygones 
SCR : ESPG:2056 CH1903+/LV95 
Rôle : variable d'entrée - délimitation du projet au canton de Vaud et délimitation des communes 

##CANTON
Nom : swissBOUNDARIES3d 
Fournisseur : swisstopo
URL : https://www.swisstopo.admin.ch/fr/modele-du-territoire-swissboundaries3d#swissBOUNDARIES3D---Download 
Date du téléchargement : 23.10.2026 
Nom de la couche de données : tlm_kantonsgebiet 
Type : vecteur polygones
ESPG:2056 CH1903+/LV95
Rôle : variable d'entrée - délimitation du projet au canton de Vaud (kantonsnummer = 22)

##TABLEAU SAU
Nom : Agriculture
Fournisseur : Etat de Vaud
URL : https://www.vd.ch/etat-droit-finances/statistique/statistiques-par-domaine/07-agriculture-et-sylviculture/agriculture#c2069805
Date du téléchargement : 28.10.2026
Nom de la couche de données : SAU_exploitations
Type : table
Rôle : variable à expliquer avec calcul de taille_moy et classe_taille - surface en hectares et nombre d'exploitations par communes

##MNT
Nom : swissALTIRegio
Fournisseur : swisstopo
URL : https://www.swisstopo.admin.ch/fr/modele-altimetrique-swissaltiregio#swissALTIRegio---Download
Date du téléchargement : 30.10.2026
Nom de la couche de données : source_pente
Type : raster GeoTIFF
SCR : ESPG:2056 CH1903+/LV95
Rôle : variable explicative - altitude et pente moyenne (alt_mean et pente_mean) pour pouvoir faire des statistiques des zones par communes et les 4 distances (dist_Lausanne, dist_Yverdon, dist_Montreux, dist_Nyon)

##LACS
Nom : swissTLMRegio
Fournisseur : swisstopo 
URL : https://www.swisstopo.admin.ch/fr/modele-du-territoire-swisstlmregio#swissTLMRegio---Download
Date du téléchargement : 23.10.2026
Nom de la couche de données : tlmregio_hydrography_lake
Type : vecteur – polygones
SCR : ESPG:2056 CH1903+/LV95
Rôle : habillage de la carte
