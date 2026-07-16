================================================================================
  CHECKLIST DE PERSISTANCE — WireMock Hub (Port 3002)
  Container : nervous_shockley (84e6b0f8a210)
  Volume : volume:/data
  Date : 2026-07-10
================================================================================

## PRÉREQUIS
────────────────────────────────────────────────────────────────────────────────
1. Accéder à http://localhost:3002/hub/
2. Vérifier que le projet 55553c0a-c4e3-4259-b955-99e10077edcf existe

## TEST DE PERSISTENCE — Procédure
────────────────────────────────────────────────────────────────────────────────
Pour chaque section ci-dessous :

  ÉTAPE 1 — AVANT REDÉMARRAGE :
    → Note la présence/quantité des données via l'UI ou l'API
  ÉTAPE 2 — Redémarrer le container :
    podman stop nervous_shockley && podman rm nervous_shockley
    podman run -d -p 3002:3000 -v volume:/data ghcr.io/ykagano/wiremock-hub:latest
  ÉTAPE 3 — APRÈS REDÉMARRAGE :
    → Accéder à http://localhost:3002/hub/
    → Vérifier que les données sont toujours présentes
    → Comparer avec les notes de l'Étape 1

================================================================================

## 1. PROJECTS
────────────────────────────────────────────────────────────────────────────────
URL API : GET http://localhost:3002/api/projects

Ce qu'il faut vérifier :
  [ ] Le projet "55553c0a-c4e3-4259-b955-99e10077edcf" existe toujours
  [ ] Le nom du projet est conservé
  [ ] La description est conservée
  [ ] La date de création (createdAt) n'a pas changé
  [ ] Le nombre total de projets est identique

================================================================================

## 2. INSTANCES WIREDOCK (WireMock Instances)
────────────────────────────────────────────────────────────────────────────────
URL API : GET http://localhost:3002/api/wiremock-instances?projectId=<project-id>

Ce qu'il faut vérifier :
  [ ] Toutes les instances WireMock sont toujours listées
  [ ] Le nom de chaque instance est conservé
  [ ] L'URL de chaque instance est conservée
  [ ] Le statut isActive est conservé (true/false)
  [ ] Le projectId de rattachement est conservé
  [ ] Les IDs des instances n'ont pas changé

================================================================================

## 3. STUBS (Mappings)
────────────────────────────────────────────────────────────────────────────────
URL API : GET http://localhost:3002/api/stubs?projectId=<project-id>

Ce qu'il faut vérifier :
  [ ] Le nombre total de stubs est identique
  [ ] Chaque stub conserve son ID unique
  [ ] Le nom de chaque stub est conservé
  [ ] La description est conservée
  [ ] Le mapping JSON (request/response) est conservé intégralement
  [ ] Le statut isActive est conservé (true/false)
  [ ] Le numéro de version (version) est conservé
  [ ] La category (ADHOC/OFFICIAL) est conservée
  [ ] Les dates createdAt et updatedAt sont conservées

================================================================================

## 4. AUTHENTIFICATION (si activée)
────────────────────────────────────────────────────────────────────────────────
URL API : GET http://localhost:3002/api/admin/users (admin uniquement)

Ce qu'il faut vérifier :
  [ ] Les utilisateurs créés existent toujours
  [ ] Les usernames sont conservés
  [ ] Les rôles (ADMIN/USER) sont conservés
  [ ] La session de l'utilisateur connecté est restaurée (si tokens persistés)

================================================================================

## 5. AUDIT LOGS (si implémentés)
────────────────────────────────────────────────────────────────────────────────
URL API : GET http://localhost:3002/api/audit-logs?limit=50

Ce qu'il faut vérifier :
  [ ] Les logs d'audit des actions précédentes sont conservés
  [ ] Les timestamps (createdAt) sont conservés
  [ ] Les actions (create, update, delete, sync, etc.) sont conservées
  [ ] Les entityTypes et entityIds sont conservés
  [ ] Les userIds associés sont conservés

================================================================================

## 6. SCÉNARIOS (si implémentés)
────────────────────────────────────────────────────────────────────────────────
URL API : GET http://localhost:3002/api/scenarios?projectId=<project-id>

Ce qu'il faut vérifier :
  [ ] Les scénarios créés existent toujours
  [ ] Le nom du scénario est conservé
  [ ] Le type (STATIC/STATEFUL/PROXY/FAULT/DYNAMIC) est conservé
  [ ] La category (ADHOC/OFFICIAL) est conservée
  [ ] Le statut isOfficial est conservé
  [ ] Le numéro de version (version) est conservé
  [ ] Les étapes (steps) du scénario sont conservées
  [ ] Les versions (scenarioVersions) sont conservées

================================================================================

## 7. DONNÉES WIREDOK (côté instance WireMock externe)
────────────────────────────────────────────────────────────────────────────────
URL API : GET http://localhost:8080/__admin/mappings
         GET http://localhost:8080/__admin/requests

Ce qu'il faut vérifier (si les stubs ont été syncés) :
  [ ] Les mappings WireMock sont toujours présents
  [ ] Les logs de requêtes (request logs) sont toujours présents
  [ ] Les scénarios WireMock sont dans le bon état
  ⚠ NOTE : Ces données NE PERSISTENT PAS via le volume du Hub
           (elles sont dans l'instance WireMock externe, pas dans Hub)

================================================================================

## 8. VÉRIFICATION DU FICHIER BASE DE DONNÉES
────────────────────────────────────────────────────────────────────────────────
Commande :
  podman exec nervous_shockley ls -la /data/
  podman exec nervous_shockley cat /data/wiremock-hub.db  # ou nom réel

Ce qu'il faut vérifier :
  [ ] Le fichier SQLite existe dans /data/
  [ ] La taille du fichier n'est pas nulle (0 octets)
  [ ] Le fichier est le même après redémarrage (même taille)

================================================================================

## RÉSUMÉ DES RÉSULTATS
────────────────────────────────────────────────────────────────────────────────

Section                    | Avant | Après | Résultat
---------------------------+-------+-------+----------
Projects                   |       |       |
  - Projet 55553c0a...     |       |       |
  - Nombre total           |       |       |
WireMock Instances         |       |       |
  - Nombre d'instances     |       |       |
  - Noms/URLs              |       |       |
Stubs                      |       |       |
  - Nombre de stubs        |       |       |
  - Mapping JSON intact    |       |       |
  - isActive               |       |       |
  - Category               |       |       |
Authentication             |       |       |
  - Utilisateurs           |       |       |
  - Rôles                  |       |       |
Audit Logs                 |       |       |
  - Logs conservés         |       |       |
Scenarios                  |       |       |
  - Scénarios              |       |       |
  - Étapes                 |       |       |
  - Versions               |       |       |
Fichier DB                 |       |       |
  - Fichier existe         |       |       |
  - Taille identique       |       |       |

================================================================================
  RÉSULTAT FINAL : [ ] PERSISTANCE OK  [ ] PERSISTANCE KO
================================================================================