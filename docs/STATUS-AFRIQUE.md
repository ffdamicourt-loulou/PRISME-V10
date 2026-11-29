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

## 29/11 (suite) — CORRECTION ZONES BLANCHES (photo Fabrice) TERMINÉE
Diagnostic (af-fill2.js, scan raster 0.01° + attribution BFS aux blocs adjacents) :
1. Sahara central (106 452 km², centre 9.32E 24.17N) : trou réel de couverture hyperknot aux frontières DZ/LY/NE. Comblé par rustines corridor (façon Asie apatch.js) : af-patch.js (= apatch.js, A=afrique) → DZ +63 449 km², LY +16 767, NE +7 876, ajoutés à final + blocs + LOD (L1 si ≥400 DP 0.03, L2 si ≥25 DP 0.008, L3 DP 0.0005), corridors archivés patches/<ISO>-corridor.geojson. Re-scan : plus que des micro-îlots ≤9 km².
2. Ghana : bloc incomplet (62 % aire, hyperknot n'avait que 10/16 régions). 6 relations OSM récupérées (10211892 GH-OT, 10212837 GH-NE, 10212838 GH-SV, 10212839 GH-BE, 10212840 GH-AF, 10212841 GH-WN) via api.openstreetmap.org/api/0.6/relation/ID/full + osmrel2geojson.js → af1 GH refait : 1 boucle, aire 245 253 km², sondes Kumasi/BonoEst/Oti TERRE.
3. Ilemi (SS/KE, 3 302 + 69 km²) : comblé (SS +1 809+47 km², KE +1 448+22). Lac Turkana (7 537 km²) et lac Abbe (346 km²) = EAU, NON comblés (normal). Vallée du Nil EG/SD (W3b) = eau, gardée.
Packages refaits + re-push GitHub pays/{GH,DZ,LY,NE,SS,KE}/ (commit 7b9b3528). PIÈGE : mauvais push initial vers afrique/pays/<ISO>/data/ (structure GitHub = pays/<ISO>/ à plat) → 30 fichiers supprimés (delete_file), arborescence afrique/ purgée.
Cartes régénérées : afrique-v10-fin.html (826 317 o) + afrique-v10-lod.html (1 179 737 o), bbox -25.36..63.50 / -37.20..40.56.
PIÈGE : afprobe pair/impair → faux EAU quand un point est dans le corridor + un autre fragment (rendu SVG = nonzero, correct). Vérifier avec règle nonzero en cas de doute.
Outil : af-fill2.js ISO-fenêtre scan trous (vectorisation Int32Array, dv, tri ids.sort()).

## 29/11 (2e tour) — LACS ET ZONES BLANCHES COMBLÉS (photo Fabrice 2)
Cause racine des blancs restants : les GRANDS LACS absents du source hyperknot + scan qui ignorait silencieusement les clusters touchant le bord de fenêtre (lacs connectés aux rivières). Outil afvecscan.js (winding nonzero par ps = rendu SVG exact) + BORDKEEP=1.
Comblés (af-patch.js, anneaux attribués par BFS aux blocs adjacents) :
- lac Victoria 67 405 km2 (TZ +69 anneaux, UG +71, KE +16)
- lac Malawi 31 039 km2 (MW +3, TZ +1, MZ +1)
- lac Nasser principal 6 207 km2 (EG +20 anneaux dont vallée du Nil, SD +2)
- lac Kivu 2 331 km2 (CD +5, RW +1) + résidu 62 km2 (CD/RW)
- lac Abbe 207 km2 (ET +1, DJ +1) [tour 1 : seul le tour du lac était couvert]
- Zambèze/Kariba 3 610 km2 (ZM +2, ZW +4)
- Sahara DZ/LY/NE : trous ré-attribués via VRAIES frontières OSM (relations 192756/192758/192786) : 99,97 % Algérie (DZ +88 044 km2) ; l'intersection Niger/Libye/Algérie re-scannée : propre (micro-lots <=5 km2)
- micro-lambeaux UG/KE/CD/RW/ET/BI/SD/EG (3-40 km2 chacun)
Vérifié BLANC->COUVERT (sondes winding) : Victoria, Malawi, Nasser, Kivu, Zambèze, Kariba, Ghana, Sahara, Abbe, Albert, Edward, Mweru, Turkana.
CG (Congo-Brazzaville) : scanné, AUCUN trou terrestre >6 km2 (les blancs vus = océan + estuaire, normal).
Finesse : Afrique = Asie (DP 0.0025, LOD L1 0.03/L2 0.008/L3 fin) ; EUROPE plus fine (anneaux admin exacts eps 0.0003). 53/53 packages ont 3 niveaux LOD.
Repack + push GitHub : pays/{GH,UG,CD,ZM,KE,ET,BI,RW,SD,DJ,LY,NE,EG,ZW,MW,MZ,TZ,DZ} (commits 7cf0f8f6..f1a5ee43) + cartes/afrique-v10-fin.html (1.0 Mo) + cartes/afrique-v10-lod.html (1.4 Mo).
\n
## Tour 3 (fin) — Somalie, EH, Sahara Mali, LOD L1 plus fin
- Somalie (SO) : relation OSM 192779 cassee (2 chaines, breches 11/24 km) -> SO reconstruit par union de 3 sources propres : bloc original hyperknot (GitHub) + Natural Earth Somalia + NE Somaliland (entite separee dans NE). 5 ps/1127 pts. Sondes 8 villes + ocean + voisins OK.
- Sahara occidental (EH) : pays entier absent -> construit depuis OSM relation 2559126. 54e pays.
- Sahara Mali : trou 67 598 km2 comble (ML +1 anneau, DZ +2).
- Mweru ZM/TZ/CD, Madagascar nord, MZ micro, DJ golfe de Tadjoura : patches.
- LOD L1 : tol 0.03 -> 0.012 (tue les liseres blancs du niveau monde). aflod + afpack rejoues pour les 54 pays.
- Diagnostic cle : les trous Somalie des scans BORDKEEP etaient des slivers marins (cote plus a l'ouest qu'intuitivement) -> toujours verifier un BLANC contre une ville reelle avant patch.
- Livre : 54 paquets pays/ + cartes/afrique-v10-fin.html (1,04 Mo) + cartes/afrique-v10-lod.html (792 Ko, DEC=2 pour passer la limite memoire 16 MiB du push ; le HTML plein 1,54 Mo ne passe pas).

## Tour 4 — TEST MAROC : reconstruction OSM exacte (29/11 soir)
- Constat utilisateur : cartes Asie/Europe ~25 Mo vs Afrique 1,5 Mo. Diagnostic : tolerances LOD identiques (aflod=alod), L3 sans simplification ; la cause = densite des sources (blocs afrique ~196k pts au total) + grille a1.js 0.002 deg + DP 0.0025, et non un algo plus agressif. Europe = anneaux exacts eps 0.0003.
- MAROC reconstruit depuis OSM relation 3630439 (proper, sans WS) : mkmaroc.js (jonction tolerante 0.02, corde maritime Al Hoceima 0.13 deg - en pleine mer, cote a 35.23 vs corde a 35.40), coupe WS (ligne 27.66 OSM reutilisee), mkblock.js anneaux exacts SANS DP : 2392 pts (incl WS!) -> 5879 pts (proper seul), 106 Ko gz.
- BONUS : l'ancien bloc MA couvrait AUSSI le Sahara occidental (bbox jusqu'a 21.24N) -> chevauchement avec EH corrige. MA et EH sont maintenant disjoints.
- Sondes 11/11 OK (Rabat, Casablanca, Marrakech, Agadir, Fes, Tanger, Oujda, Tarfaya dedans ; Laayoune/Dakhla -> EH, Oran -> DZ, Tindouf -> DZ, Nouakchott -> MR).
- LOD MA : L1 216 / L2 300 / L3 5879 pts. aflod OK 54 pays. Cartes regenerees : fin 1 065 369 o ; lod 1 565 623 o ; d2 787 163 o.
- Pousse GitHub : pays/MA (fin, lod, meta), cartes/afrique-v10-fin.html, cartes/afrique-v10-lod.html. Verifie raw 200 + md5.
- Gain mesure : ~4x plus de points sur le Maroc propre, fidelite OSM maximale (plus de grille 220 m). Methodes generalisables aux 54 pays via mkmaroc.js (relations nationales) - mais chaque pays a ses pieges (fentes maritimes, enclaves, revendications).