# PRISME — Carte AFRIQUE v10 (TERMINÉE 29/11)
Mêmes méthodes et spécifications que l'Europe et l'Asie : blocs fin (silhouette terre, raster 0.002°, frontières communes = sujets hyperknot mutuels, --nomaskholes), LOD 3 niveaux (L1 monde DP 0.03 îles>=400 km², L2 continent DP 0.008 îles>=25, L3 = fin), package par pays (data fin+lod + meta + regions/departements/villes), un pays après l'autre.

## Chaîne canonique par pays
1. `bash tools/dlaf.sh ISO` — sujets hyperknot geojson/high/iso2/ISO (liste api.github → lists/ISO.list, téléchargement raw). PIÈGE : rate limit api.github ~60/h non authentifié.
2. `node tools/af1.js ISO "Nom" --nomaskholes [--halfisles pour archipels]` → out/final/ISO.json.gz + blocs/ (dissolution raster des frontières internes, DP 0.0025, fermeture x1).
3. `node tools/afprobe.js ISO lon lat "Ville" ...` — sondes capitales/villes (les sondes côtières en frange = EAU normal).
4. ailes50 (si >8 boucles) : à appliquer comme en Asie.
5. `node tools/aflod.js ISO` → out/lod/ISO.json.gz {iso,nom,L:[L1,L2,L3]}.
6. `bash tools/afpack.sh ISO` → pays/ISO/{data,meta,regions,departements,villes} + b64.
7. Push GitHub pays/ISO/ (fin+lod b64 + meta.json), batch <=850 Ko, séquentiel.

## FAITS — 29/11 : 52/52 pays hyperknot TERMINÉS
Tous (fin + LOD 3 niveaux + package local pays/<ISO>/ + push GitHub PRISME-V10 pays/<ISO>/ fin+lod b64 + meta.json) :
SN GM BJ TG CV KM ST MU RW BI LS SZ GA GW LR SL NE ML BF ER DJ CI GH GN MR CG TD CM CF KE UG ZW ZM MW AO NA BW TN MA ET SD SS SO NG EG DZ LY MZ MG CD ZA GQ TZ (53 fichiers fin = 52 pays + doublon d'ID éventuel à vérifier ; liste GitHub à 141 dirs).
Sondes capitales : 52/52 TERRE (seuls points EAU = sondes volontaires en mer/franges côtières, ex. Saint-Louis, Lomé-côte : normal).
Chiffres marquants : SN 7/1467, CD 8/7019, EG 53/4849, ZA 6/3892, DZ 2/3949, ER 135 boucles (Dahlak, à élaguer si demandé), GQ 5/343, TZ 105/5800.

## CARTES HTML (29/11)
- afrique-v10-fin.html (792 169 o) : 53 blocs pays niveau fin, liseré blanc 0.052 doublé comme 2811c, noms FR au survol. Générateur : tools/af1html.js (= a1html.js, sans calque Russie).
- afrique-v10-lod.html (1 147 253 o) : 159 blocs = 53 pays × 3 niveaux, bascule auto L1/L2/L3 (L2 <33% monde, L3 <10%), préchargement arrière-plan. Générateur : tools/aflodhtml.js (= alodhtml.js, sans calque Russie).
- bbox commune : lon -25.36..63.50, mercator -37.20..40.56.

## RESTANTS
SC (Seychelles), EH (Sahara occidental) : absents hyperknot — extraction OSM directe si Fabrice la demande.
ER 135 boucles (îles Dahlak) : élagage éventuel type ailes50.
Régions/départements/villes : dossiers vides prêts dans chaque package.

## PIÈGES
- stdout bash souvent remplacé par la liste des fichiers publiés → toujours écrire les logs dans /home/user/afrique/*.log puis relire.
- /home/user/afrique purgé à chaque reset → lists/ + out/ + pays/ sont dans artifacts/afrique (persistant). data/ retéléchargeable via dlaf.sh.
- Stockage artefacts : limite stricte (~500 Mo) → garder artifacts < ~400 Mo ; purge v9 doublons faite le 28/11 (132 Mo restants).
- af1.js écrit blocs/ → mkdir blocs AVANT (sinon ENOENT à la fin, out/final déjà écrit).
