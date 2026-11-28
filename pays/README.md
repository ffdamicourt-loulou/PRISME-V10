# PRISME V10 — Archives par pays

Une archive par pays (référence : carte LOD -REVISION-2811c, filets doublés).

## Structure
pays/<ID>/
  <ID>-fin.json.gz.b64        — géométrie finale (bordures nets) du pays
  <ID>-lod.json.gz.b64        — géométrie LOD (3 niveaux de zoom L0/L1/L2)
  meta.json                   — ISO, nom FR, md5, tailles, version
  RU : fichiers supplémentaires -est (partie asiatique) et calque-jonction (frontière Europe/Asie)

Fichiers > 900 Ko découpés : <nom>.000.b64, <nom>.001.b64, ... (chaque partie ≤ 700 000 caractères, lignes de 60 000).

## Reconstituer un fichier
cat <ID>-fin.json.gz.*.b64 <ID>-fin.json.gz.b64 2>/dev/null | base64 -d > <ID>-fin.json.gz
gunzip -c <ID>-fin.json.gz > <ID>-fin.json
(les parties doivent être concaténées dans l'ordre 000, 001, ... ; pour les fichiers non découpés, un seul .b64)

## Ajouts futurs prévus (structure évolutive)
Chaque archive pourra être complétée avec :
  regions/       — tracé des régions du pays
  departements/   — tracé des départements / provinces
  villes/        — noms et positions des villes
Les archives locales (pays/<ID>/) contiennent déjà ces dossiers vides prêts à remplir.

## Manifeste
MANIFEST.json — liste des archives : id, nom_fr, octets, md5 (des tar.gz locaux d'origine).
Le dépôt racine contient aussi backup-2811c/ (archive complète du projet) et les .json.gz.b64 individuels des blocs.
