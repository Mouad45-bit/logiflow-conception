# CLI-05 — Détail d'une livraison (Delivery Details)

## 1. Objectif

Permettre au client de consulter les informations complètes
d'une livraison, de suivre son évolution, de consulter
les informations du livreur affecté et d'effectuer
les actions autorisées selon son statut.

## 2. Acteur

Client authentifié (CLIENT).

## 3. Points d'entrée

| Interface | Action |
|---|---|
| CLI-01 — Home | View delivery |
| CLI-03 — Review & Confirmation | View delivery après confirmation |
| CLI-04 — My Deliveries | View delivery |
| CLI-08 — Notifications | Sélection d'une notification associée à une livraison |

## 4. Composants de l'interface

| Composant | Description |
|---|---|
| Header | Titre Delivery details et flèche de retour. |
| Delivery overview | Référence, statut, date de création et prix. |
| Delivery progress | Progression globale de la livraison. |
| Assigned driver | Informations du livreur affecté. |
| Pickup information | Informations d'enlèvement. |
| Drop-off information | Informations de remise. |
| Package information | Caractéristiques du colis. |
| Delivery timeline | Historique des événements de la livraison. |
| Footer | Actions ou message selon le statut. |

L'en-tête et la zone d'actions inférieure restent fixes.

Le contenu central est défilable verticalement.

La barre de navigation principale est masquée,
car CLI-05 constitue une interface secondaire.

## 5. Informations générales

La section Delivery overview affiche :

- La référence unique de la livraison.
- Le statut actuel.
- La date de création.
- Le prix total de la livraison en MAD.

Les informations sont consultables en lecture seule.

## 6. Progression de la livraison

La section Delivery progress représente les principales
étapes du cycle de vie de la livraison.

| Étape | Description |
|---|---|
| Confirmed | La demande de livraison a été créée. |
| Scheduled | La livraison a été planifiée. |
| Picked up | Le colis a été récupéré par le livreur. |
| Delivered | Le colis a été remis au destinataire. |

Les étapes accomplies sont représentées par des indicateurs
verts accompagnés d'une coche.

Les étapes restantes sont représentées par des indicateurs
gris.

Un message contextuel informe le client de l'état actuel
de sa livraison.

| Statut | Message |
|---|---|
| Pending | Waiting for driver assignment. |
| In transit | Your package is on its way. |
| Delivered | Your package has been delivered. |

En cas d'annulation ou d'échec, la progression conserve
les étapes réellement accomplies et affiche un message
correspondant à l'état final de la livraison.

## 7. Informations du livreur

### Livreur non affecté

Lorsque la livraison est en attente d'affectation,
la section Assigned driver affiche :

- Not assigned yet.
- We are arranging your delivery.

Aucune action de contact n'est disponible.

### Livreur affecté

Lorsque le livreur est affecté, la section affiche :

- Son nom d'affichage.
- Sa photo de profil ou un avatar par défaut.
- Son rôle.
- Les informations du véhicule utilisé.
- Un bouton de contact, lorsque celui-ci est autorisé.

Après la livraison, les informations historiques
du livreur restent consultables, mais son contact
n'est plus disponible depuis cette interface.

## 8. Informations détaillées

Les informations de la livraison sont réparties
dans trois cartes Expand / Collapse.

### Pickup information

- Nom de l'expéditeur.
- Numéro de téléphone.
- Adresse d'enlèvement.
- Date et créneau de disponibilité.
- Instructions d'enlèvement.

### Drop-off information

- Nom du destinataire.
- Numéro de téléphone.
- Adresse de remise.
- Date et créneau de disponibilité.
- Instructions de remise.

### Package information

- Catégorie du colis.
- Description.
- Poids en kilogrammes.
- Dimensions en centimètres.
- Indicateur de fragilité.
- Instructions particulières.

Chaque carte dispose de deux états :

- Collapsed : affichage des informations essentielles.
- Expanded : affichage des informations complètes.

Le chevron droit indique une carte réduite.
Le chevron bas indique une carte développée.

Contrairement à CLI-03, aucun bouton Edit n'est disponible,
car la livraison est déjà confirmée.

## 9. Chronologie de la livraison

La section Delivery timeline présente l'historique
des événements métier associés à la livraison.

Chaque événement contient :

- Un indicateur visuel.
- Le libellé de l'événement.
- Sa date et son heure.
- Une courte description.

Les événements sont affichés du plus récent
au plus ancien.

Exemple :

| Événement | Description |
|---|---|
| Delivered | Package delivered successfully. |
| In transit | Package collected successfully. |
| Picking up | Driver on the way to pickup. |
| Scheduled | Delivery assigned and scheduled. |
| Confirmed | Delivery request created. |

### Fonctionnement

La chronologie constitue également une carte
Expand / Collapse.

- Elle est initialement réduite.
- Un chevron droit indique son état réduit.
- Un chevron bas indique son état développé.
- Le développement affiche l'ensemble des événements.
- La réduction masque les événements sans modifier les données.

La chronologie s'appuie sur les événements métier pertinents
issus du cycle de vie de la livraison.

Les événements purement techniques ne sont pas exposés
au client.

## 10. Actions selon le statut

Les actions disponibles évoluent selon l'état
de la livraison.

| Statut | Suivi GPS | Annulation | Contact livreur |
|---|---|---|---|
| Pending | Non | Oui | Non |
| Scheduled | Non | Oui | Oui |
| Picking up | Oui | Non | Oui |
| In transit | Oui | Non | Oui |
| Delivered | Non | Non | Non |
| Cancelled | Non | Non | Non |
| Failed | Non | Non | Non |

### Track delivery

Permet d'accéder à CLI-06 (Live Tracking)
pour suivre la livraison en temps réel.

### Cancel delivery

Permet d'accéder à CLI-07 (Delivery Cancellation)
pour demander l'annulation de la livraison.

### Contact driver

Permet de contacter le livreur affecté lorsque
l'état de la livraison l'autorise.

### Livraison terminée

Lorsqu'une livraison est terminée avec succès,
la zone inférieure affiche le message :

`Delivery completed`

Ce message est informatif et ne constitue pas
un bouton interactif.

Les conditions définitives d'annulation et de contact
seront précisées avec les règles du cycle de vie.

## 11. Variantes de l'interface

Les différentes variantes correspondent à une seule
interface dynamique adaptée au statut de la livraison.

| Variante | Statut | Particularité |
|---|---|---|
| CLI-05-A | Pending | Livreur non affecté et annulation disponible. |
| CLI-05-B | In transit | Livreur affecté et suivi GPS disponible. |
| CLI-05-C | Delivered | Livraison terminée et consultation uniquement. |

Une maquette supplémentaire illustre la chronologie
développée après défilement vertical de CLI-05-B.

## 12. Navigation

| Action | Destination ou comportement |
|---|---|
| Back | Revenir à l'interface précédente valide. |
| Chevron | Développer ou réduire une carte. |
| Track delivery | CLI-06 — Live Tracking. |
| Cancel delivery | CLI-07 — Delivery Cancellation. |
| Contact driver | Contacter le livreur affecté. |

Lorsque CLI-05 est accessible après la confirmation
d'une livraison dans CLI-03, le retour ne doit pas
rouvrir le formulaire déjà confirmé.

## 13. États particuliers

### Chargement

Un indicateur de chargement est affiché pendant
la récupération des informations.

### Erreur

En cas d'échec de récupération des données,
un message explicite est affiché.

Le client peut relancer le chargement.

### Livraison inaccessible

Lorsque la livraison n'existe pas ou que le client
n'est pas autorisé à la consulter, le système refuse
l'accès et affiche un message approprié.

### Actualisation

Les informations, le statut, la progression,
la chronologie et les actions disponibles sont actualisés
selon le dernier état connu de la livraison.

## 14. Règles de gestion

| ID | Règle |
|---|---|
| RG-CLI05-01 | Seul un client authentifié peut accéder à l'interface. |
| RG-CLI05-02 | Le client consulte uniquement ses propres livraisons. |
| RG-CLI05-03 | Les informations de la livraison sont en lecture seule. |
| RG-CLI05-04 | Le statut affiché correspond au dernier état métier connu. |
| RG-CLI05-05 | La progression reflète les étapes réellement accomplies. |
| RG-CLI05-06 | La chronologie contient uniquement les événements métier pertinents. |
| RG-CLI05-07 | Les événements sont triés du plus récent au plus ancien. |
| RG-CLI05-08 | La chronologie est initialement réduite. |
| RG-CLI05-09 | Le développement ou la réduction d'une carte ne modifie aucune donnée métier. |
| RG-CLI05-10 | Les informations du livreur sont disponibles uniquement après affectation. |
| RG-CLI05-11 | Le contact du livreur est limité aux états autorisés. |
| RG-CLI05-12 | Le suivi GPS est accessible uniquement pendant les phases autorisées. |
| RG-CLI05-13 | L'annulation est disponible uniquement lorsque l'état métier l'autorise. |
| RG-CLI05-14 | Une livraison terminée, annulée ou échouée reste consultable. |
| RG-CLI05-15 | Les autorisations et les conditions métier des actions sont vérifiées côté serveur. |
| RG-CLI05-16 | Le retour depuis une livraison confirmée ne doit pas rouvrir son formulaire de création. |

## 15. Maquettes

### CLI-05-A — Pending

![CLI-05-A - Pending](CLI05-A/CLI05-A.svg)

### CLI-05-B — In transit

![CLI-05-B - In Transit](CLI05-B/CLI05-B.svg)

### CLI-05-C — Delivered

![CLI-05-C - Delivered](CLI05-C/CLI05-C.svg)

### Delivery timeline — Expanded

![CLI-05-B - Delivery Timeline](CLI05-B/timeline.svg)

## 16. Points à préciser

- Cycle de vie définitif de la livraison.
- Correspondance entre les états métier et les statuts affichés.
- Conditions définitives d'annulation.
- Modalités et restrictions de contact du livreur.
- Stratégie d'actualisation des données.
- Liste des événements métier visibles par le client.

## 17. Interfaces associées

- CLI-01 : Home.
- CLI-03 : Review & Confirmation.
- CLI-04 : My Deliveries.
- CLI-06 : Live Tracking.
- CLI-07 : Delivery Cancellation.
- CLI-08 : Notifications.