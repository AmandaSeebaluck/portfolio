# README - Projet personnel : Taille des exploitations agricoles vaudoises
Auteure : Amanda Seebaluck - UNIL, GeoInfo2 semestre d'automne 2026

## Structure du répertoire
```
├── content
│   ├── apropos.md
│   ├── portfolio.md
│   ├── projet_geoinfo2.ipynb
│   ├── rapport_final.md
│   └── img
│      └── ma_photo.png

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

# Données
Groupes QGIS : source (données brutes), temp (résultats intermédiaires), input (tableau_analyse : entrée de la régression), results (results_predictions : prédictions, résidus, intervalles 95 %).




```

Plus d'informations concernant l'utilisation de ce répertoire sont disponibles dans l'[étape II du projet](https://gse-unil.github.io/2026_Geoinformatique_II/project/etape2/).

