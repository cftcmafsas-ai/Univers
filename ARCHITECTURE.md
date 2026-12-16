# Mode de fonctionnement central d’UNIVERS

Ce document décrit le fonctionnement de base à construire dans le site UNIVERS. Il ne couvre pas AUTH, les comptes, les mots de passe, les sessions ni la connexion des utilisateurs : ces sujets sont volontairement hors périmètre pour le moment.

## 1. Rôle d’UNIVERS

UNIVERS est le centre de pilotage et le point de passage commun des applications. Il doit :
- présenter le registre officiel des applications et leur état actif ou désactivé ;
- ouvrir les applications actives depuis une interface centrale ;
- fournir le mécanisme commun d’échange entre applications ;
- transmettre les demandes et événements d’une application à une autre ;
- servir de point d’accès aux services et aux données centrales existants ;
- éviter que chaque application développe son propre système de communication ou son propre stockage.

UNIVERS ne doit pas recréer les fonctions métier déjà assurées par les applications.

## 2. Applications actives

Seules ces trois applications sont actives :
1. **UNIVERS NUAGE** — fichiers, dossiers, photos, documents et messagerie.
2. **UNIVERS CONTACT INTELLIGENT** — carnet central, fiches et historique des échanges.
3. **UNIVERS CALENDRIER** — agenda et événements.

Toutes les autres entrées restent désactivées tant qu'elles ne sont pas reconstruites et raccordées. Elles ne doivent pas être présentées comme des applications actives.

Adresses officielles :
- UNIVERS : https://univers.rodolphetorrestirado.com/
- UNIVERS NUAGE : https://univers-nuage.rodolphetorrestirado.com/
- UNIVERS CONTACT INTELLIGENT : https://univers-contact-intelligent.rodolphetorrestirado.com/
- UNIVERS CALENDRIER : https://univers-calendrier.rodolphetorrestirado.com/

## 3. Mécanisme commun de communication

Le cœur d’UNIVERS doit fournir une interface commune de communication, réutilisable par les trois applications et par toute application future.

### Dans un même site / une même origine
- BroadcastChannel diffuse les événements entre les onglets et fenêtres de même origine.
- Le nom du canal et le format des messages sont définis une seule fois dans le cœur d’UNIVERS.
- Les messages portent un type d’événement, une application émettrice, une date et les données strictement nécessaires.

### Entre les sous-domaines des applications
Les sous-domaines NUAGE, CONTACT INTELLIGENT et CALENDRIER sont des origines web différentes. BroadcastChannel ne traverse pas cette séparation à lui seul.

Le cœur d’UNIVERS doit donc prévoir un relais sécurisé entre l'interface centrale et les applications intégrées :
- échange par messages de fenêtre (postMessage) ;
- liste explicite des trois origines autorisées ;
- vérification de l'origine et de la fenêtre émettrice à chaque message ;
- rejet des messages inconnus ou provenant d'une origine non autorisée ;
- aucune transmission de mot de passe, de clé secrète ou de jeton dans les messages.

Le mécanisme commun doit permettre notamment à NUAGE de signaler un nouveau document, à CONTACT INTELLIGENT de signaler une mise à jour de fiche et à CALENDRIER de signaler un événement créé ou modifié.

### Persistance et échanges entre appareils
BroadcastChannel et les messages de fenêtre ne servent qu'à communiquer dans le navigateur. Les informations qui doivent être conservées ou partagées entre appareils restent dans les services et le stockage central existants. Supabase Realtime peut transmettre les changements lorsque le service central correspondant est effectivement utilisé.

## 4. Services centraux existants à réutiliser

- app-storage : opérations sur les fichiers et dossiers.
- app-records : enregistrements communs des applications.
- app-preferences : préférences des applications.
- central-contacts : gestion des contacts centraux.
- storage-sync-manifest : suivi de synchronisation des fichiers ; son ancienne adresse de site doit être corrigée avant utilisation.

Les tables, les enregistrements, les fichiers et les buckets existants sont des données à préserver. Le présent travail ne doit ni les vider ni les supprimer.

## 5. Éléments techniques à traiter séparément

Les fonctions serveur suivantes ont été examinées et leur code actuel renvoie une erreur HTTP 410 au lieu d'assurer le service annoncé :
- create-app-session
- register-managed-app
- manage-central-users
- manage-app-service-permissions
- service-connections
- communication-hub
- contacts-hub
- mon-nuage-messaging-hub

Elles ne font pas partie du mécanisme de communication navigateur à construire. Leur retrait éventuel est une opération distincte, à faire seulement après vérification de leurs références et dépendances. Ne supprimer aucune table ou donnée pour les retirer.

## 6. État de réalisation du cœur UNIVERS

### Déjà ajouté dans le dépôt UNIVERS

- `univers-apps.json` : registre central des trois applications actives. Les cartes et listes de l'interface sont générées depuis ce registre ; une future application autorisée pourra être ajoutée au registre sans réécrire les listes de l'interface.
- `univers-core.js` : interface JavaScript commune exposée sous `window.UNIVERS`, avec registre consultable, ouverture centralisée, publication et réception d'événements.
- `BroadcastChannel` : canal commun `univers-central-v1` pour les onglets de même origine.
- Relais `postMessage` : envoi vers les fenêtres d'applications ouvertes par UNIVERS et réception limitée aux trois origines déclarées et aux fenêtres suivies.
- `index.html` : l'interface charge désormais le cœur et affiche uniquement les trois applications actives depuis le registre.

### Vérifications effectuées

- Les trois fichiers ont été relus après écriture dans GitHub.
- Le fichier JavaScript passe une vérification de syntaxe.
- Le registre JSON est valide et contient exactement les trois applications actives.
- L'interface charge le cœur et contient les trois emplacements de rendu attendus.

### Ce qui n'est pas encore raccordé

- Les trois applications ne reçoivent pas encore ce mécanisme tant que leur propre code n'a pas été raccordé. Cette étape vient après la validation du cœur UNIVERS.
- Le service de stockage central n'est pas encore utilisable depuis l'interface : les fonctions serveur existantes exigent un contexte d'autorisation. Aucun accès non sécurisé ni clé secrète n'a été ajouté au navigateur. Le cœur expose une façade qui signale explicitement que ce raccordement reste à faire.
- Le relais entre domaines ne peut échanger qu'avec les fenêtres ouvertes et suivies par UNIVERS ; les applications devront ensuite intégrer le récepteur commun.

## 7. Ordre de réalisation

1. Terminer le cœur central d'UNIVERS, notamment le raccordement sécurisé au stockage central existant.
2. Vérifier le cœur et son fonctionnement sur le site UNIVERS.
3. Raccorder ensuite UNIVERS NUAGE, UNIVERS CONTACT INTELLIGENT et UNIVERS CALENDRIER au même mécanisme, sans changer leurs données ni leurs fonctions métier.
4. Vérifier les échanges entre les trois applications et la conservation des données par les services centraux existants.

## 8. Limites de cette étape

- AUTH, comptes, mots de passe, sessions et connexion utilisateur sont hors périmètre.
- Aucun nouveau projet Supabase.
- Aucune suppression de table, bucket, compte, fichier ou enregistrement.
- Les modifications du site passent par GitHub ; aucune intervention dans le tableau de bord Cloudflare.
- Les applications inactives ne sont pas reconstruites pendant cette étape.