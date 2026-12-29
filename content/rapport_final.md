# Rapport final

## Données

| Couche | Fournisseur | Type | Lien | Téléchargé le | SCR | Résolution / échelle | Rôle |
|---|---|---|---|---|---|---|---|
| source_accidents | OFROU | Vecteur, points | [Accidents](https://data.geo.admin.ch/ch.astra.unfaelle-personenschaeden_alle/unfaelle-personenschaeden_alle/unfaelle-personenschaeden_alle_2056.csv.zip) | 28 décembre 2026 | EPSG:2056 | - | Variable à expliquer |
| source_arrets | OFT | Vecteur, points | [Arrêts](https://data.geo.admin.ch/browser/index.html#/collections/ch.bav.haltestellen-oev) | à compléter | EPSG:2056 | - | Variable explicative |
| source_statpop | OFS | Table (coordonnées d'hectares) | [STATPOP 2024](https://www.bfs.admin.ch/bfs/fr/home/statistiques/catalogues-banques-donnees.assetdetail.36171301.html) | 28 décembre 2026 | EPSG:2056 | 100 m | Variable explicative (population) |
| mnt_lausanne.tif | swisstopo | Raster | [swissALTI3D](https://www.swisstopo.admin.ch/de/hoehenmodell-swissalti3d) | 28 décembre 2026 | EPSG:2056 | 2 m | Variables explicatives (altitude, pente) |
| source_routes | swisstopo | Vecteur, lignes | [swissTLM3D](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swisstlm3d) | 28 décembre 2026 | EPSG:2056 | précision métrique | Variables explicatives (longueur, intersections), habillage |
| source_communes | swisstopo | Vecteur, polygones | [swissTLM3D](https://www.swisstopo.admin.ch/fr/modele-du-territoire-swisstlm3d) | 28 décembre 2026 | EPSG:2056 | précision métrique | Zone d'étude, habillage |
| gis_osm_pois_free, gis_osm_pois_a_free | Contributeurs OpenStreetMap (Geofabrik) | Vecteur, points et polygones | [Geofabrik Suisse](https://download.geofabrik.de/europe/switzerland.html) | 08.11.2026 | EPSG:4326, reprojeté en EPSG:2056 | - | Variables explicatives (commerces, écoles) |
| gis_osm_traffic_free | Contributeurs OpenStreetMap (Geofabrik) | Vecteur, points | [Geofabrik Suisse](https://download.geofabrik.de/europe/switzerland.html) | 08.11.2026 | EPSG:4326, reprojeté en EPSG:2056 | - | Variable explicative (passages piétons) |
| gis_osm_roads_free | Contributeurs OpenStreetMap (Geofabrik) | Vecteur, lignes | [Geofabrik Suisse](https://download.geofabrik.de/europe/switzerland.html) | 08.11.2026 | EPSG:4326, reprojeté en EPSG:2056 | - | Variable explicative (maxspeed) |
