# outdyssey-lieux

Lieux de sortie (cinémas, théâtres, salles de concert, musées, bars, restaurants, cafés, parcs, lieux de sport…) de 8 pays,
tirés d'OpenStreetMap, pour l'appli [Outdyssey](https://outdyssey.com). Un fichier par version, dans les
[Releases](https://github.com/zooreau/outdyssey-lieux/releases).

## Licence

Données © contributeurs OpenStreetMap, disponibles sous la licence
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/) — https://www.openstreetmap.org/copyright.
Ces fichiers sont une base de données dérivée, publiée sous la même licence. Si tu les réutilises, cite
« © contributeurs OpenStreetMap » et garde la même licence pour ce que tu en tires.

## Pays

Belgique (BE), Pays-Bas (NL), France métropolitaine (FR), Grande-Bretagne (GB : Angleterre, Écosse, Pays de Galles —
**sans l'Irlande du Nord**), Tchéquie (CZ), Slovaquie (SK), Luxembourg (LU), Suisse (CH).

## Ce qui est gardé

- Lieux nommés seulement, d'une catégorie de sortie (une vingtaine : cinéma, théâtre, concert, musée, galerie, zoo, parc
  d'attractions, bar, restaurant, café, glacier, salle, marché, sport, parc, réserve naturelle…).
- Forêts et bois : seulement ceux qui sont connus (étiquette `wikidata` ou `wikipedia` dans OpenStreetMap).
- Chaque lieu est rattaché à sa ville (ou commune) et, s'il y en a une, à une partie de ville (quartier, ancienne commune :
  « Ixelles, Bruxelles », « Camden, London »).

## Format

Un fichier texte compressé (`outdyssey-lieux-AAAA-MM-JJ.tsv.gz`), UTF-8, champs séparés par des tabulations. La date est
celle des extraits OpenStreetMap. Lignes commençant par `#` : commentaires (source, date, licence).

Une section par pays, ouverte par une ligne `P` ; les numéros de ville sont propres à chaque section :

| Ligne | Champs |
|---|---|
| `P` | code du pays (BE…), nom du pays, date de l'extrait de ce pays |
| `V` | numéro de la ville, identifiant OSM de sa limite, nom, autres noms (JSON), population (vide si inconnue) |
| `Q` | numéro de la partie de ville, numéro de sa ville, nom, autres noms (JSON) |
| `L` | identifiant OSM, catégorie, sports, numéro de la ville, numéro de la partie, origine de la ville, latitude, longitude, nom, autres noms (JSON), rue, numéro, code postal, localité, wikidata |

- Identifiant OSM : `n`, `w` ou `r` puis le numéro (nœud, chemin, relation) : https://www.openstreetmap.org/node/123…
- Latitude et longitude : degrés × 100 000 (entiers, précision d'environ 1 m).
- Sports : identifiants séparés par des virgules (`tennis,padel`), vide si aucun.
- Autres noms : `{"fr": "…", "nl": "…", "+": ["ancien nom", "surnom"]}` ; vide s'il n'y en a pas.
- Origine de la ville : `a` (écrite dans l'adresse du lieu), `c` (commune dont le contour contient le lieu), `p` (ville la plus
  proche, pas sûre : en Grande-Bretagne surtout).
- Localité : seulement quand elle diffère de la ville retenue.
- wikidata : numéro de l'élément Wikidata, sans le « Q » (`1809902` pour Q1809902), vide si le lieu n'en a pas.
- Les champs vides en fin de ligne sont omis (une ligne `L` peut s'arrêter après le nom).

## Mise à jour

Pas de rythme fixe : une nouvelle version est publiée quand les lieux sont refaits à partir d'extraits OpenStreetMap plus
récents (quelques fois par an). Chaque version a sa somme SHA-256 dans le texte de sa Release. Les anciennes versions
restent disponibles.

## Fabrication

Outil `tools/build-places.js` du dépôt de l'appli (extraits [Geofabrik](https://download.geofabrik.de/), lecture `.osm.pbf`,
communes d'après les limites administratives d'OpenStreetMap).
````
