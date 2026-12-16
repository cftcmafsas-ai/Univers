# Organisation centrale d’UNIVERS

Ce document fixe l’organisation cible du système. UNIVERS est l’unique centre de pilotage, d’authentification, d’autorisations et de stockage. Les applications ne créent pas de comptes, de sessions ou de stockages indépendants.

## 1. Applications actives

Seules ces trois applications sont actives dans l’organisation actuelle :

| Application | Rôle |
|---|---|
| UNIVERS NUAGE | Fichiers, dossiers, photos, documents et messagerie |
| UNIVERS CONTACT INTELLIGENT | Carnet central, fiches et historique des échanges |
| UNIVERS CALENDRIER | Agenda et événements |

Toute autre application visible dans l’interface doit rester désactivée tant qu’elle n’a pas été reconstruite et raccordée. Elle ne doit pas être présentée comme une application active.

## 2. Responsabilités d’UNIVERS

UNIVERS est responsable de :

1. **Identité et session** — un seul compte Supabase Auth et une seule session ouverte depuis UNIVERS. Une application intégrée reçoit le contexte d’accès central ; elle ne demande pas un second mot de passe et ne crée pas une autre session.
2. **Registre des applications** — liste officielle des applications, leurs adresses, leur état actif/inactif et leurs droits.
3. **Autorisations** — UNIVERS décide quelles applications et quelles fonctions sont accessibles à l’utilisateur.
4. **Stockage** — les fichiers et dossiers restent dans le stockage central. Les applications ne possèdent aucun stockage indépendant.
5. **Données communes** — contacts, événements de communication, préférences et données des applications sont conservés dans le backend central.
6. **Connexions externes** — les autorisations accordées aux services externes sont gérées centralement.
7. **Communication entre applications** — UNIVERS transmet les événements utiles aux autres applications sans créer de comptes ou de données parallèles.

## 3. Organisation technique cible

Les fonctions ci-dessous sont des responsabilités logiques. Elles peuvent être réparties dans plusieurs fonctions serveur ; il ne faut pas créer une fonction différente pour chaque application si le même service central peut être réutilisé.

| Service central | Responsabilité | Base existante à réutiliser |
|---|---|---|
| Identité et accès | Vérifier la session, identifier l’utilisateur, contrôler les droits | Supabase Auth, `profiles`, `managed_apps`, `app_access` |
| Registre | Déclarer les trois applications actives et leurs adresses | `managed_apps` |
| Données communes | Enregistrer les données et préférences des applications | `app_records`, `app_preferences` |
| Stockage central | Lire, déposer, déplacer et organiser les fichiers | `app-storage`, `files`, `folders`, buckets existants |
| Synchronisation | Suivre les appareils, les transferts, les versions et les conflits | `storage-sync-manifest`, tables `storage_sync_*` |
| Contacts | Gérer les fiches et leurs rapprochements | `central-contacts`, `central_contacts` |
| Historique des échanges | Centraliser les appels, messages, pièces jointes et événements | `communication_events` et tables associées |
| Connexions externes | Gérer les autorisations et connexions de services | `service_connections` et états OAuth existants |

Les tables et les fichiers stockés sont des données : ils ne doivent pas être supprimés lors du nettoyage des anciennes fonctions.

## 4. Échanges entre les applications

Le mécanisme commun côté navigateur doit être intégré au cœur d’UNIVERS et réutilisé par les applications :

- **BroadcastChannel** sert aux échanges entre onglets et fenêtres de même origine.
- Les trois applications ont actuellement des sous-domaines différents. BroadcastChannel ne traverse pas ces origines différentes à lui seul.
- Pour une application intégrée dans UNIVERS, le shell central doit relayer les messages avec `postMessage`, en vérifiant strictement l’origine et la fenêtre émettrice.
- Pour les échanges qui doivent fonctionner entre appareils ou survivre à la fermeture du navigateur, le backend central et Supabase Realtime assurent la transmission et la persistance.

BroadcastChannel fait donc partie du mécanisme commun, mais ne remplace ni le relais sécurisé entre domaines ni la synchronisation centrale.

## 5. État constaté dans le backend existant

### À conserver et remettre en service dans l’organisation centrale

- `app-storage` : service de gestion du stockage.
- `app-records` : service de données communes des applications.
- `app-preferences` : service de préférences communes.
- `central-contacts` : service de contacts.
- `storage-sync-manifest` : service de synchronisation, à corriger notamment pour son ancienne adresse d’origine.

### Anciens points d’entrée neutralisés

Les fonctions suivantes répondent actuellement par une erreur HTTP 410 et ne réalisent plus leur fonction :

- `create-app-session`
- `register-managed-app`
- `manage-central-users`
- `manage-app-service-permissions`
- `service-connections`
- `communication-hub`
- `contacts-hub`
- `mon-nuage-messaging-hub`

Elles sont candidates au retrait après vérification de toutes les références et dépendances. Leur présence dans la liste des fonctions ne signifie pas qu’elles sont opérationnelles.

### Éléments à préserver

- Les tables de contacts, communications, fichiers, dossiers, synchronisation, connexions et préférences.
- Les buckets de stockage existants.
- Les fonctions actives qui ont encore un rôle utile, même si leur raccordement doit être revu.
- Les mécanismes de sécurité et les règles RLS existantes.

## 6. Blocage identifié à corriger

Le contrôle d’accès actuellement partagé par `app-storage`, `app-records` et `app-preferences` vérifie le jeton Supabase puis cherche une autorisation dans `app_access`, reliée à `managed_apps`.

Lors de l’inventaire, les tables `managed_apps` et `app_access` ne contenaient aucune ligne. Dans cet état, ces fonctions ne peuvent pas reconnaître les trois applications via ce mécanisme. Le registre et les autorisations centrales doivent donc être initialisés proprement avant de raccorder les applications.

## 7. Ordre de réalisation

1. Stabiliser le cœur UNIVERS : session unique, registre des trois applications, autorisations et relais de communication.
2. Vérifier les services centraux et leurs règles d’accès sans toucher aux données.
3. Retirer les anciens points d’entrée neutralisés uniquement après vérification de leurs appels et dépendances.
4. Raccorder UNIVERS NUAGE, UNIVERS CONTACT INTELLIGENT et UNIVERS CALENDRIER au même mécanisme.
5. Vérifier le parcours complet depuis UNIVERS, puis les échanges entre applications et la synchronisation entre appareils.

## 8. Règles de nettoyage

- Aucun compte, fichier, dossier, bucket, table ou enregistrement central n’est supprimé dans le cadre du nettoyage du code.
- Aucun nouveau projet Supabase n’est créé.
- Les modifications du site passent par GitHub ; aucune intervention dans le tableau de bord Cloudflare.
- Une fonction ne doit être supprimée qu’après vérification de ses appels, tâches planifiées, déclencheurs et dépendances.
- Les applications inactives restent désactivées et ne sont pas reconstruites dans cette étape.
