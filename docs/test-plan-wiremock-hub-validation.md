# Plan de Test de Validation — WireMock Hub

**Projet :** Service de gestion des bouchons — SI MCO Maintenance Navale  
**Date :** 2026-07-14  
**Auteur :** Direction Technique  
**Version :** 1.0

---

## 1. Objectif

Valider que WireMock Hub répond aux exigences fonctionnelles et non-fonctionnelles du programme MCO.

---

## 2. Environnement de test

### Option A — Local (dev)
```bash
# Terminal 1 — Backend
cd packages/backend && pnpm run dev        # port 3001

# Terminal 2 — Frontend
cd packages/frontend && pnpm run dev       # port 5173
```
UI : http://localhost:5173

### Option B — All-in-One Docker
```bash
# Prérequis : Podman Machine démarrée
podman machine start

cd allinone && docker compose up -d
```
UI : http://localhost:3000/hub/

---

## 3. Compte Administrateur

Le premier utilisateur créé est automatiquement ADMIN.

```bash
# Créer via API
curl -X POST http://localhost:5173/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin1234"}'
```

---

## 4. Tests Fonctionnels

### 4.1 Authentification et Gestion des Rôles

| # | Action | Données | Résultat attendu | Statut |
|---|--------|---------|------------------|--------|
| 4.1.1 | Inscription premier utilisateur | user: `admin`, pass: `admin1234` | Création réussie, rôle = ADMIN | [ ] |
| 4.1.2 | Inscription deuxième utilisateur | user: `test`, pass: `test1234` | Création réussie, rôle = USER | [ ] |
| 4.1.3 | Login avec credentials valides | admin / admin1234 | Token JWT retourné, redirection vers /projects | [ ] |
| 4.1.4 | Login avec mauvais mot de passe | admin / wrong | Message "Invalid credentials" | [ ] |
| 4.1.5 | Login avec utilisateur inexistant | nologin / xxx | Message "Invalid credentials" | [ ] |
| 4.1.6 | Tentative d'inscription double | admin / admin1234 (déjà créé) | Erreur "Username already exists" | [ ] |
| 4.1.7 | Validation formulaire | user: `ab`, pass: `1234` | Erreurs de validation (min 3 char user, min 6 char pass) | [ ] |
| 4.1.8 | Logout | depuis l'interface | Redirection vers login, token supprimé | [ ] |
| 4.1.9 | Refresh token | POST /api/auth/refresh | Nouveau accessToken, ancien invalide | [ ] |
| 4.1.10 | Menu admin | Bouton logout visible dans sidebar (admin only) | Liens "Paramètres" + "Journal d'audit" visibles pour ADMIN | [ ] |

### 4.2 Gestion des Projets

| # | Action | Données | Résultat attendu | Statut |
|---|--------|---------|------------------|--------|
| 4.2.1 | Créer un projet | name: `Projet NAV-01`, desc: `Test MCO` | Projet créé, affiché dans la liste | [ ] |
| 4.2.2 | Lister les projets | — | Liste avec compteurs de stubs | [ ] |
| 4.2.3 | Voir un projet | ID du projet créé | Page de détail avec instances et stubs | [ ] |
| 4.2.4 | Mettre à jour un projet | changer name/desc | Projet mis à jour | [ ] |
| 4.2.5 | Dupliquer un projet | ID projet + suffix | Nouveau projet copié (stubs + instances) | [ ] |
| 4.2.6 | Supprimer un projet | ID projet | Projet + dépendances (stubs, instances) supprimés | [ ] |

### 4.3 Gestion des Instances WireMock

| # | Action | Données | Résultat attendu | Statut |
|---|--------|---------|------------------|--------|
| 4.3.1 | Ajouter une instance | name: `WM-RECETTE-01`, url: `http://localhost:8091` | Instance ajoutée | [ ] |
| 4.3.2 | Vérifier la santé (health check) | Instance WM-RECETTE-01 | Statut healthy/unhealthy affiché | [ ] |
| 4.3.3 | Mettre à jour une instance | Changer URL | Instance mise à jour | [ ] |
| 4.3.4 | Supprimer une instance | Instance ajoutée | Instance supprimée | [ ] |
| 4.3.5 | Bulk update instances | Liste complète d'instances | Remplacement atomique + sync optionnelle | [ ] |
| 4.3.6 | Récupérer mappings depuis WM | URL instance | Liste des mappings WireMock | [ ] |
| 4.3.7 | Récupérer requests depuis WM | URL instance | Journal des requêtes reçues par WM | [ ] |
| 4.3.8 | Effacer le journal requests | URL instance | Journal vidé | [ ] |
| 4.3.9 | Supprimer un mapping WM | ID mapping | Mapping supprimé de WM | [ ] |
| 4.3.10 | Reset instance WM | Instance | Tous mappings supprimés de WM | [ ] |
| 4.3.11 | Reset scenarios WM | Instance | Scenarios remis à "Started" | [ ] |

### 4.4 Gestion des Stubs

#### 4.4.1 CRUD de base

| # | Action | Données | Résultat attendu | Statut |
|---|--------|---------|------------------|--------|
| 4.4.1.1 | Créer un stub GET | method: GET, url: /api/navire, status: 200 | Stub créé en SQLite | [ ] |
| 4.4.1.2 | Créer un stub POST | method: POST, url: /api/commande, status: 201, body: JSON | Stub créé | [ ] |
| 4.4.1.3 | Créer un stub avec pattern | urlPattern: /api/navire/.* | Stub créé avec regex | [ ] |
| 4.4.1.4 | Éditer un stub | Modifier mapping | Stub mis à jour, version incrémentée | [ ] |
| 4.4.1.5 | Supprimer un stub | ID stub | Stub supprimé | [ ] |
| 4.4.1.6 | Supprimer tous les stubs | Projet | Tous les stubs supprimés | [ ] |
| 4.4.1.7 | Suppression en lot | Sélectionner 3 stubs | 3 stubs supprimés | [ ] |

#### 4.4.2 Éditeur de mapping

| # | Action | Détails | Résultat attendu | Statut |
|---|--------|---------|------------------|--------|
| 4.4.2.1 | Éditeur JSON | Ouvrir l'éditeur de mapping | Monaco Editor avec coloration syntaxique | [ ] |
| 4.4.2.2 | Ajouter matcher | request.headers.Content-Type = application/json | Matcher généré correctement | [ ] |
| 4.4.2.3 | Ajouter body pattern | request.body equalToJson | Body pattern généré correctement | [ ] |
| 4.4.2.4 | Réponse personnalisée | Status 200, headers, body JSON | Mapping complet | [ ] |
| 4.4.2.5 | Stubs actifs/inactifs | Toggle isActive | Stub désactivé ne répond pas via WM | [ ] |

#### 4.4.3 Sync vers WireMock

| # | Action | Détails | Résultat attendu | Statut |
|---|--------|---------|------------------|--------|
| 4.4.3.1 | Sync d'un stub | Bouton "Sync" sur un stub | Mapping créé sur WM, ID WM stocké | [ ] |
| 4.4.3.2 | Sync all stubs | Bouton "Sync All" | Reset WM + tous stubs activés sur WM | [ ] |
| 4.4.3.3 | Sync sans reset | Sync avec resetBeforeSync=false | Stub ajouté sans supprimer les autres | [ ] |
| 4.4.3.4 | Sync vers instance inactive | Instance non- reachable | Erreur informative | [ ] |
| 4.4.3.5 | Mapping bidirectionnel | Modifier stub dans Hub → resync → WM mis à jour | Mapping WM mis à jour | [ ] |

#### 4.4.4 Test de stub

| # | Action | Détails | Résultat attendu | Statut |
|---|--------|---------|------------------|--------|
| 4.4.4.1 | Test d'un stub | Bouton "Test" sur stub syncé | Requête envoyée à WM, résultat match/mismatch | [ ] |
| 4.4.4.2 | Test avec overrides | Surcharger URL/headers/body | Requête envoyée avec overrides | [ ] |
| 4.4.4.3 | Test multi-instances | 2 instances WM actives | Résultats affichés par instance | [ ] |
| 4.4.4.4 | Test stub fault | Stub de type fault | Message d'erreur (impossible à tester) | [ ] |

### 4.5 Gestion des Scénarios (États Filés)

| # | Action | Données | Résultat attendu | Statut |
|---|--------|---------|------------------|--------|
| 4.5.1 | Créer un scenario | name: `NavireScanario`, category: `OFFICIAL` | Scenario créé | [ ] |
| 4.5.2 | Ajouter une étape | status: `Started`, next: `NavireInspecte` | Étape ajoutée | [ ] |
| 4.5.3 | Éditer un état | Changer le nom d'un status | Tous les stubs liés mis à jour (propagation auto) | [ ] |
| 4.5.4 | Supprimer une étape | Étape intermédiaire | Étape supprimée | [ ] |
| 4.5.5 | Réordonner | Drag & drop | Ordre conservé | [ ] |
| 4.5.6 | Lier un stub à un scenario | Via éditeur de mapping | Fields scenarioName, requiredScenarioState, newScenarioState | [ ] |
| 4.5.7 | Reset scenario via WM | Bouton sur Registered Stubs | POST /__admin/scenarios/reset exécuté | [ ] |

### 4.6 Import/Export

#### 4.6.1 Import depuis WireMock (Recording)

| # | Action | Détails | Résultat attendu | Statut |
|---|--------|---------|------------------|--------|
| 4.6.1.1 | Start recording | targetBaseUrl: `http://real-service:8080` | Enregistrement activé sur WM | [ ] |
| 4.6.1.2 | Stop recording | — | Arrêt enregistrement, stubs générés | [ ] |
| 4.6.1.3 | Start recording all | Projet + targetBaseUrl | Enregistrement sur toutes instances | [ ] |
| 4.6.1.4 | Import request | Depuis le journal des requests | Stub créé avec mappings corrects | [ ] |

#### 4.6.2 Import OpenAPI

| # | Action | Détails | Résultat attendu | Statut |
|---|--------|---------|------------------|--------|
| 4.6.2.1 | Import OpenAPI JSON | Fichier spec.json | Stubs générés pour chaque opération | [ ] |
| 4.6.2.2 | Import OpenAPI YAML | Fichier spec.yaml | Stubs générés pour chaque opération | [ ] |
| 4.6.2.3 | Import spec invalide | JSON non-OpenAPI | Erreur "Not a valid OpenAPI/Swagger spec" | [ ] |
| 4.6.2.4 | Import grand fichier | Spec > 1 Mo | Limité à 5 Mo, erreur si dépassé | [ ] |

#### 4.6.3 Import/Export WireMock

| # | Action | Détails | Résultat attendu | Statut |
|---|--------|---------|------------------|--------|
| 4.6.3.1 | Export projets | Bouton Export | Fichier mappings[] format WireMock | [ ] |
| 4.6.3.2 | Import mappings | Fichier exporté + projectId | Stubs restaurés | [ ] |
| 4.6.3.3 | Import legacy | Format ancien Hub (stubs[]) | Conversion et import réussi | [ ] |

### 4.7 Journal des Requêtes (Requests View)

| # | Action | Détails | Résultat attendu | Statut |
|---|--------|---------|------------------|--------|
| 4.7.1 | Voir les requests | Page Requests | Liste des requêtes reçues par WM | [ ] |
| 4.7.2 | Voir détails request | Cliquer sur une request | Payload affiché (corps décodé base64/gzip) | [ ] |
| 4.7.3 | Limite de requêtes | ?limit=50 | Seules 50 requêtes retournées | [ ] |
| 4.7.4 | Créer stub depuis request | Bouton "Create Stub" | Formulaire pré-rempli, stub créé | [ ] |

### 4.8 Vue Mappings

| # | Action | Détails | Résultat attendu | Statut |
|---|--------|---------|------------------|--------|
| 4.8.1 | Voir mappings WM | Page Mappings | Liste des mappings actifs sur WM | [ ] |
| 4.8.2 | Supprimer mapping WM | Bouton delete sur mapping | Mapping supprimé de WM | [ ] |

### 4.9 Serveur MCP (Model Context Protocol)

| # | Action | Détails | Résultat attendu | Statut |
|---|--------|---------|------------------|--------|
| 4.9.1 | Endpoint MCP | POST /api/mcp | Server répond avec capabilities/tools | [ ] |
| 4.9.2 | MCP via nginx | POST /hub/api/mcp (all-in-one) | Proxy nginx fonctionne | [ ] |
| 4.9.3 | Outils MCP (projets) | list_projects, create_project, etc. | Fonctionnels | [ ] |
| 4.9.4 | Outils MCP (stubs) | list_stubs, create_stub, test_stub, sync_stub | Fonctionnels | [ ] |
| 4.9.5 | Outils MCP (instances) | list_instances, create_instance, mappings, requests | Fonctionnels | [ ] |
| 4.9.6 | Outils MCP (recording) | start_recording, stop_recording | Fonctionnels | [ ] |

---

## 5. Tests Non-Fonctionnels

### 5.1 Persistance des Données

| # | Test | Détails | Résultat attendu | Statut |
|---|------|---------|------------------|--------|
| 5.1.1 | Données en mémoire | Créer projet + stubs, redémarrer serveur | Données persistent (SQLite) | [ ] |
| 5.1.2 | Volume Docker | -v data:/data | Données persistent entre conteneurs | [ ] |
| 5.1.3 | Migration DB ancienne | Ancien chemin → nouveau /data | Migration automatique (entrypoint.sh) | [ ] |
| 5.1.4 | BDD corrompue | Arrêt brutal, relancer | Recovery sans corruption | [ ] |

### 5.2 Traçabilité / Audit

| # | Test | Détails | Résultat attendu | Statut |
|---|------|---------|------------------|--------|
| 5.2.1 | Log de login | POST /api/auth/login | AuditLog créé (action=login, userId, ip) | [ ] |
| 5.2.2 | AuditLog dans BDD | Interroger table AuditLog | Entrées avec action, entityType, entityId, metadata | [ ] |
| 5.2.3 | AuditLog sur delete | Supprimer un stub | AuditLog créé (action=delete, entityType=Stub) | [ ] |
| 5.2.4 | AuditLog sur create | Créer un stub | AuditLog créé (action=create, entityType=Stub) | [ ] |
| 5.2.5 | AuditLog sur update | Modifier un stub | AuditLog créé (action=update) | [ ] |
| 5.2.6 | AuditLog sur sync | Sync stub | AuditLog créé (action=sync, action=sync_all) | [ ] |
| 5.2.7 | AuditLog projet | Créer/Modifier/Supprimer/Dupliquer projet | AuditLog créé (action=create/update/delete/duplicate) | [ ] |
| 5.2.8 | AuditLog instance | Créer/Modifier/Supprimer instance | AuditLog créé (action=create/update/delete) | [ ] |
| 5.2.9 | AuditLog clear requests | Vider logs WM | AuditLog créé (action=clearRequests) | [ ] |
| 5.2.10 | AuditLog delete mapping | Supprimer mapping WM | AuditLog créé (action=deleteMapping) | [ ] |
| 5.2.11 | AuditLog reset | Reset instance WM | AuditLog créé (action=reset) | [ ] |
| 5.2.12 | AuditLog scenarios reset | Reset scenarios WM | AuditLog créé (action=resetScenarios) | [ ] |
| 5.2.13 | Vue Audit Logs | Page /audit-logs (admin only) | Liste filtrable avec action, entityType, userId, timestamp | [ ] |
| 5.2.14 | Export logs audit | Bouton Export (CSV/JSON) | Fichier exporté avec toutes les colonnes | [ ] ✅ |
| 5.2.15 | Purge logs | POST /api/audit/logs/purge | Logs supprimés selon critères | [ ] |
| 5.2.16 | Rétention logs | — | Purge possible mais pas de politique automatique | [ ] ⚠️ |

### 5.3 Sécurité

| # | Test | Détails | Résultat attendu | Statut |
|---|------|---------|------------------|--------|
| 5.3.1 | Authentification requise | Accéder /api/projects sans token | 401 Unauthorized | [ ] |
| 5.3.2 | Token expiré | Utiliser token expiré | 401, demande refresh | [ ] |
| 5.3.3 | Refresh token | POST /api/auth/refresh | Nouveau accessToken | [ ] |
| 5.3.4 | Hash mot de passe | Interroger BDD table User | passwordHash en bcrypt, jamais en clair | [ ] |
| 5.3.5 | Prévention XSS | Input avec `<script>` | Échappé par l'éditeur Monaco | [ ] |
| 5.3.6 | MCP non auth | POST /api/mcp sans token | Fonctionnel (consistant avec le reste) | [ ] |
| 5.3.7 | Admin vs User | Créer 2ème user, essayer de faire des ops | Rôle USER peut tout faire (pas de RBAC fin) | [ ] ⚠️ |
| 5.3.8 | Docker all-in-one | Pas d'auth par défaut | L'auth est activée par défaut dans les deux versions | [ ] ✅ |
| 5.3.9 | Page login | Accéder à /hub/ sans token | Redirection vers /login | [ ] |
| 5.3.10 | Accès protégé | Accéder à /projects sans token | Redirection vers /login | [ ] |
| 5.3.11 | Vue audit logs | Accès /audit-logs par USER | Refusé (403 ou redirection) | [ ] |
| 5.3.12 | Paramètres | Page /settings accessible | Modification JWT settings | [ ] |

### 5.4 Isolation Environnementale

| # | Test | Détails | Résultat attendu | Statut |
|---|------|---------|------------------|--------|
| 5.4.1 | Multi-projets | 2 projets indépendants | Stubs d'un projet n'apparaissent pas dans l'autre | [ ] |
| 5.4.2 | Multi-instances | 2 instances WM dans même projet | Stubs sync sur les 2 | [ ] |
| 5.4.3 | Instance inactive | isActive=false | Stub non syncé vers cette instance | [ ] |

### 5.5 Performance

| # | Test | Détails | Résultat attendu | Statut |
|---|------|---------|------------------|--------|
| 5.5.1 | Load stubs | 100 stubs dans un projet | Liste chargée en < 2s | [ ] |
| 5.5.2 | Sync all | 50 stubs, 2 instances | Sync complet en temps raisonnable | [ ] |
| 5.5.3 | Import spec | 50 opérations OpenAPI | Import complet < 5s | [ ] |

### 5.6 Portabilité

| # | Test | Détails | Résultat attendu | Statut |
|---|------|---------|------------------|--------|
| 5.6.1 | Standalone Docker | Hub seul, pas de WireMock intégré | Hub accessible, registrez instances externes | [ ] |
| 5.6.2 | All-in-One Docker | Container unique, port 3000 | Hub + WM + nginx, port unique | [ ] |
| 5.6.3 | ECS/Fargate | Task definition avec volume EFS | Déploiement fonctionnel | [ ] |

---

## 6. Mapping Exigences vs Réalité

### 6.1 Exigences du document test-persistence.md

| Exigence | Implémenté ? | Commentaires |
|----------|:-----------:|-------------|
| **Simuler appels REST/SOAP** | REST: OUI / SOAP: PARTIEL | WireMock supporte REST nativement. SOAP = mapping manuel (pas de génération WSDL). |
| **Réponses statiques et dynamiques** | PARTIEL | Réponses statiques: OK. Templating: partiel (via enableTemplating). Pas de scripting Java/JQ. |
| **Gestion d'état (scénarios)** | OUI | Scenarios WireMock implémentés avec éditeur visuel + propagation auto des états. |
| **Injection de pannes** | PARTIEL | Support API (faultType, faultPercentage, faultResponseCode, faultResponseMessage) — pas encore dans l'UI Hub. |
| **Latence configurable** | PARTIEL | Support API (responseDelay, responseDelayUnit) — pas encore dans l'UI Hub. |
| **Support SOAP (WSDL)** | NON | Pas de génération depuis WSDL. Mapping manuel uniquement. |
| **Référentiel de scénarios versionné** | PARTIEL | Stubs ont un champ `version`, mais pas de système de versioning complet (Git-like). |
| **Console d'administration** | OUI | Interface complète (projets, stubs, instances, scenarios). |
| **Double administration (int./test)** | PARTIEL | Système de rôles ADMIN/USER existe mais pas de cloisonnement par "espace de nommage". |
| **Traçabilité systématique** | OUI | AuditLog sur login, stub create/update/delete/sync, project create/update/delete/duplicate, instance create/update/delete/reset/clearRequests/deleteMapping/resetScenarios. |
| **Export pour audit** | OUI | Export CSV/JSON via POST /api/audit/logs/export, purge via POST /api/audit/logs/purge. |
| **Isolation par environnement** | OUI | Multi-projets, instances actives/inactives. |
| **Non-intrusivité** | OUI | Routing via configuration d'environnement (URLs des instances). |
| **Réutilisabilité des scénarios** | OUI | Import/Export WireMock-compatible, duplication de projets. |
| **Import OpenAPI/Swagger** | OUI | Support JSON et YAML. |
| **Import depuis requêtes enregistrées** | OUI | Import depuis les logs de requests WM. |
| **Auto-test des stubs** | OUI | Test direct depuis l'UI vers les instances WM. |
| **Déploiement on-premise** | OUI | Docker, SQLite, aucune dépendance cloud. |
| **Open source** | OUI | Licence MIT. |
| **Sécurité (auth/habilitation)** | OUI | JWT + bcrypt. Login/Register/Logout/Refresh. Pages protégées (login requis). Vue audit logs réservée ADMIN. Settings modifiables. RBAC fin non implémenté (admin vs user fonctionnellement identique). |
| **Portabilité (hors WSO2)** | OUI | Hub fonctionne standalone, Hub + WM dans même container. |

### 6.2 Écarts Critiques Identifiés

| Priorité | Écart | Impact MCO |
|----------|-------|------------|
| **HAUTE** | Pas de support SOAP natif (pas de WSDL) | Le programme MCO utilise des services SOAP legacy. Nécessite mapping manuel. |
| **HAUTE** | Pas d'export des logs d'audit pour audit | Exigence forte du programme militaire audité. |
| **HAUTE** | Pas de politique de rétention des logs | Exigence non couverte. |
| **MOYENNE** | Pas d'injection de pannes via l'UI | Nécessaire pour tester les comportements d'erreur. |
| **MOYENNE** | Pas de configuration de latence | Nécessaire pour simuler des services lents. |
| **MOYENNE** | Rôles ADMIN/USER sans différence fonctionnelle | "Double administration" pas réellement implémentée. |
| **MOYENNE** | Pas de module Fichiers Stub | Les flux fichiers (sync/async) ne sont pas supportés. |
| **FAIBLE** | Versioning incomplet des stubs | Pas de Git-like, juste un compteur de version. |
| **FAIBLE** | Pas de test conformance (comparaison au contrat) | Microcks a cette fonctionnalité, WireMock Hub non. |

---

## 7. Scénarios de Test End-to-End

### Scénario 1 : Création complète d'un stub REST

```
1. Se connecter (admin / admin1234)
2. Créer un projet "NAV-TEST-01"
3. Ajouter une instance WireMock (http://localhost:8091)
4. Créer un stub:
   - GET /api/navires
   - Status: 200
   - Headers: Content-Type: application/json
   - Body: [{"id":"D654","nom":"Chevreuil","statut":"OPERATIONNEL"}]
5. Sync le stub vers WireMock
6. Tester le stub (bouton Test)
7. Vérifier via curl que WM répond correctement:
   curl http://localhost:8091/api/navires
```

### Scénario 2 : Workflow Recording → Stub

```
1. Démarrer enregistrement sur WM:
   POST /api/wiremock-instances/{id}/recording/start
   { "targetBaseUrl": "http://real-service:8080" }
2. Envoyer une requête au service réel (via WM)
3. Arrêter enregistrement:
   POST /api/wiremock-instances/{id}/recording/stop
4. Aller dans Requests, voir la requête capturée
5. Créer un stub à partir de la request capturée
6. Sync et tester le stub généré
```

### Scénario 3 : Import OpenAPI

```
1. Se connecter
2. Créer projet "API-IMPORT-TEST"
3. Importer un spec OpenAPI (JSON ou YAML)
   POST /api/stubs/import-openapi
   { "projectId": "...", "content": "<spec>", "format": "json" }
4. Vérifier que tous les endpoints ont été importés
5. Sync tous les stubs importés
6. Tester chaque stub importé
```

### Scénario 4 : Scénarios filés (stateful)

```
1. Créer un scenario "NavigationScenario"
2. Ajouter des étapes:
   - Started → NavireDetecte
   - NavireDetecte → NavireInspecte
   - NavireInspecte → NavireValide
3. Créer 3 stubs liés au scenario:
   - Stub 1: required=Started, new=NavireDetecte
   - Stub 2: required=NavireDetecte, new=NavireInspecte
   - Stub 3: required=NavireInspecte, new=NavireValide
4. Sync vers WM
5. Envoyer les 3 requêtes séquentiellement
6. Vérifier que chaque requête correspond au bon stub
7. Reset scenario → revenir à Started
```

### Scénario 5 : Persistance et résilience

```
1. Créer projet + 5 stubs + 2 instances
2. Arrêter le serveur backend
3. Redémarrer le serveur
4. Vérifier que toutes les données persistent
5. Si Docker: stopper + redémarrer le container
6. Vérifier que les données persistent à travers les redémarrages
```

### Scénario 6 : Export/Import complet

```
1. Avoir un projet avec plusieurs stubs
2. Exporter les stubs:
   GET /api/stubs/export?projectId=XXX
3. Créer un nouveau projet "CLONE-TEST"
4. Importer les stubs exportés:
   POST /api/stubs/import
   { "projectId": "YYY", "data": { "mappings": [...] } }
5. Comparer les stubs importés avec les originaux
6. Sync les stubs importés vers de nouvelles instances
```

---

## 8. Matrice de Couverture des Exigences

| Réf. Exigence | Coverage | Statut |
|---------------|:--------:|--------|
| Support REST | 100% | ✅ Couvert |
| Support SOAP | 0% | ❌ Non couvert |
| Réponses statiques | 100% | ✅ Couvert |
| Réponses dynamiques (templating) | 30% | ⚠️ Partiel |
| Gestion d'état (scénarios) | 90% | ✅ Couvert |
| Injection de pannes | 0% | ❌ Non couvert |
| Latence configurable | 0% | ❌ Non couvert |
| Référentiel versionné | 40% | ⚠️ Partiel |
| Console admin | 100% | ✅ Couvert |
| Double administration | 30% | ⚠️ Partiel |
| Traçabilité (logs) | 40% | ⚠️ Partiel |
| Export audit | 0% | ❌ Non couvert |
| Rétention logs | 0% | ❌ Non couvert |
| Isolation environnement | 90% | ✅ Couvert |
| Non-intrusivité | 100% | ✅ Couvert |
| Import OpenAPI | 100% | ✅ Couvert |
| Import WireMock | 100% | ✅ Couvert |
| Import recording | 100% | ✅ Couvert |
| Auto-test stubs | 100% | ✅ Couvert |
| On-premise | 100% | ✅ Couvert |
| Open source | 100% | ✅ Couvert |
| Auth/JWT | 80% | ⚠️ Partiel |
| Multi-instances | 100% | ✅ Couvert |

**Couverture globale estimée : ~65%**

---

## 9. Recommandations pour le Programme MCO

### 9.1 Pour le module WS Stub (REST)

WireMock Hub est **satisfaisant pour le REST** :
- Import OpenAPI couvrant la génération depuis contrats existants
- Éditeur visuel pour affinement manuel
- Support des scénarios filés
- Auto-test intégré
- Persistance SQLite robuste

### 9.2 Pour le module WS Stub (SOAP)

WireMock Hub **ne remplace pas Microcks** pour le SOAP :
- Pas de génération depuis WSDL
- Mapping manuel nécessaire (fastidieux pour des WSDL volumineux)
- Recommandation : utiliser Microcks pour SOAP, WireMock Hub en complément ciblé pour la logique avancée

### 9.3 Fonctionnalités à développer avant adoption

| Fonctionnalité | Effort estimé | Priorité |
|---------------|:-------------:|:--------:|
| Export logs d'audit | Faible | **HAUTE** |
| Politique de rétention des logs | Moyenne | **HAUTE** |
| Support SOAP (WSDL import) | Élevé | **MOYENNE** |
| Injection de pannes via l'UI | Faible | **MOYENNE** |
| Configuration de latence | Faible | **MOYENNE** |
| RBAC fonctionnel (Admin ≠ User) | Moyenne | **MOYENNE** |
| Versioning Git-like des stubs | Moyenne | **FAIBLE** |
| Module Fichiers Stub | Élevé | **BASSE** |

### 9.4 Verdict

WireMock Hub est **un outil solide pour le bouchonnage REST** avec une bonne UX, mais **ne couvre pas l'ensemble des exigences MCO**. L'architecture hybride recommandée (Microcks + WireMock Hub) semble la plus adaptée :

- **Microcks** : SOAP (WSDL), REST (OpenAPI), generation automatique, test conformance
- **WireMock Hub** : logique avancée non couverte par Microcks, scenarios complexes, self-service pour les équipes de test
- **WSO2 API Manager** : routage (comme prévu dans le document)