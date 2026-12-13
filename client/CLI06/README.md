# CLI-06 — Suivi en temps réel (Live Tracking)

## 1. Objectif

Permettre au client de suivre en temps réel la progression
géographique de sa livraison, de consulter la position
du livreur affecté et de connaître son heure d'arrivée
estimée au prochain point de livraison.

## 2. Acteur

Client authentifié (CLIENT).

## 3. Point d'entrée

Bouton `Track delivery` depuis CLI-05 (Delivery Details).

Le suivi GPS est accessible uniquement lorsque la livraison
possède l'un des statuts suivants :

- Picking up.
- In transit.

## 4. Composants de l'interface

| Composant | Description |
|---|---|
| Header | Flèche de retour, titre Live tracking et indicateur Live. |
| Delivery overview | Référence, statut et message contextuel. |
| Interactive map | Position du livreur, points de livraison et itinéraires. |
| Map controls | Zoom et recentrage sur le livreur. |
| GPS update indicator | Indicateur d'actualisation de la position GPS. |
| Bottom Sheet | Informations relatives à l'arrivée estimée. |
| Assigned driver | Informations du livreur et bouton de contact. |

La carte constitue le composant principal de l'interface.

La barre de navigation principale est masquée,
car CLI-06 constitue une interface secondaire.

## 5. Carte interactive

La carte affiche les éléments géographiques associés
à la livraison sélectionnée.

### Marqueurs

| Marqueur | Description |
|---|---|
| Pickup point | Point d'enlèvement du colis. |
| Drop-off point | Point de remise du colis. |
| Driver location | Dernière position GPS valide du livreur affecté. |
| Picked up | Point d'enlèvement déjà traité. |

Le point d'enlèvement est représenté par un marqueur bleu
avant la récupération du colis.

Après récupération, il devient vert et contient une coche.

Le livreur est représenté par un marqueur contenant
une icône de véhicule.

### Itinéraires

| Représentation | Signification |
|---|---|
| Ligne bleue continue | Itinéraire restant jusqu'au prochain point. |
| Ligne grise discontinue | Trajet ultérieur indicatif ou portion déjà parcourue. |

L'itinéraire affiché est adapté à la phase actuelle
de la livraison.

Dans le cadre d'une tournée comprenant plusieurs livraisons,
les adresses et les informations personnelles des autres
clients ne sont pas exposées.

### Contrôles cartographiques

| Action | Comportement |
|---|---|
| Zoom in (+) | Augmenter le niveau de zoom. |
| Zoom out (-) | Réduire le niveau de zoom. |
| Recenter | Recentrer la carte sur le livreur. |
| Pan | Déplacer manuellement la carte. |

La carte permet également les gestes tactiles habituels,
notamment le déplacement et le zoom à deux doigts.

La consultation de la carte ne nécessite pas
la géolocalisation du client.

## 6. Phases du suivi

### CLI-06-A — Picking up

Le livreur se dirige vers l'adresse d'enlèvement.

L'interface affiche :

- La position actuelle du livreur.
- Le point d'enlèvement.
- Le point de remise.
- L'itinéraire actif vers l'expéditeur.
- L'itinéraire ultérieur indicatif.
- L'heure estimée d'enlèvement.
- La durée et la distance restantes.
- Le créneau de disponibilité de l'expéditeur.

Message contextuel :

`Your driver is heading to the pickup location.`

### CLI-06-B — In transit

Le colis a été récupéré et est en cours d'acheminement.

L'interface affiche :

- La position actuelle du livreur.
- Le point d'enlèvement marqué comme accompli.
- Le point de remise.
- La portion déjà parcourue de l'itinéraire.
- L'itinéraire restant vers le destinataire.
- L'heure estimée de remise.
- La durée et la distance restantes.
- Le créneau de disponibilité du destinataire.

Message contextuel :

`Your package is on its way.`

### Comparaison

| Information | Picking up | In transit |
|---|---|---|
| Prochaine destination | Expéditeur | Destinataire |
| ETA | Estimated pickup | Estimated drop-off |
| Distance restante | Jusqu'à l'enlèvement | Jusqu'à la remise |
| Pickup point | En attente | Accompli |
| Drop-off point | En attente | En attente |
| Contact livreur | Disponible | Disponible |

## 7. Heure d'arrivée estimée (ETA)

L'ETA (Estimated Time of Arrival) correspond à l'heure
d'arrivée estimée du livreur au prochain point
de la livraison.

Elle est calculée et actualisée par le système
en fonction notamment :

- De la position du livreur.
- De l'itinéraire restant.
- Des conditions de circulation.
- De la progression de la tournée.

L'interface affiche :

- L'heure d'arrivée estimée.
- La durée restante en minutes.
- La distance restante en kilomètres.

L'ETA constitue une estimation et non une garantie
d'arrivée à une heure précise.

## 8. Créneaux de disponibilité

Les créneaux de disponibilité définis dans CLI-02
restent fixes et possèdent une durée de 30 minutes.

L'interface distingue :

- Le créneau convenu avec le client.
- L'heure d'arrivée estimée du livreur.

Exemple :

| Information | Valeur |
|---|---|
| Heure de remise sélectionnée | 11:00 |
| Drop-off availability window | 10:45 - 11:15 |
| Estimated drop-off | 10:58 |

Une modification de l'ETA ne modifie pas automatiquement
le créneau de disponibilité.

### Respect du créneau

| Situation | Description |
|---|---|
| On time | L'ETA appartient au créneau convenu. |
| Early arrival | L'ETA précède le début du créneau. |
| Delayed | L'ETA dépasse la fin du créneau. |

Le système informe le client lorsqu'un retard
ou une arrivée anticipée est prévu.

## 9. Bottom Sheet

Les informations complémentaires sont présentées
dans un panneau inférieur de type Bottom Sheet.

Le panneau dispose de deux états.

### Collapsed

Le panneau affiche uniquement :

- L'heure d'arrivée estimée.
- La durée restante.
- La distance restante.

Cet état maximise l'espace disponible pour la carte.

### Expanded

Le panneau affiche :

- L'heure d'arrivée estimée.
- La durée restante.
- La distance restante.
- Le créneau de disponibilité.
- Les informations du livreur.
- Le bouton de contact du livreur.

### Fonctionnement

- Un indicateur de glissement est affiché en haut du panneau.
- Un glissement vers le haut développe le panneau.
- Un glissement vers le bas réduit le panneau.
- Aucun bouton de fermeture (X) n'est nécessaire.
- La réduction du panneau n'interrompt pas le suivi GPS.
- Le déplacement du panneau ne modifie aucune donnée métier.

## 10. Informations du livreur

Le panneau inférieur développé affiche :

- Le nom d'affichage du livreur.
- Sa photo de profil ou un avatar par défaut.
- Les informations du véhicule utilisé.
- Un bouton de contact.

Le bouton de contact permet de contacter le livreur
pendant les phases autorisées de la livraison.

Les restrictions définies dans CLI-05 restent applicables.

## 11. Actualisation et connexion GPS

La position du livreur est actualisée pendant
les phases autorisées du suivi.

L'interface indique l'état de disponibilité des données.

| État | Description |
|---|---|
| Live | Les données GPS sont suffisamment récentes. |
| Reconnecting | Le système tente de rétablir la connexion. |
| Location unavailable | Aucune position GPS exploitable n'est disponible. |

Un indicateur précise la dernière actualisation.

Exemples :

- Updated just now.
- Last update: 2 min ago.

### Perte de connexion

En cas d'interruption des données GPS :

- La dernière position valide reste affichée si disponible.
- L'heure de dernière actualisation est indiquée.
- Le client est informé de la perte d'actualisation.
- Aucun déplacement fictif du livreur n'est simulé.
- Une ancienne ETA n'est pas présentée comme actuelle.

Lorsque la connexion est rétablie, le suivi reprend
automatiquement à partir des nouvelles données valides.

## 12. Fin du suivi

Lorsque la livraison atteint un état terminal :

- Delivered.
- Cancelled.
- Failed.

Le suivi GPS n'est plus disponible pour le client.

Si la livraison atteint un état terminal pendant
la consultation de CLI-06, le système interrompt
le suivi et informe le client.

Le client peut revenir à CLI-05 pour consulter
l'état final et la chronologie de sa livraison.

## 13. Navigation

| Action | Destination ou comportement |
|---|---|
| Back | Revenir à CLI-05. |
| Zoom in | Agrandir la carte. |
| Zoom out | Réduire la carte. |
| Recenter | Recentrer la carte sur le livreur. |
| Swipe up | Développer le panneau inférieur. |
| Swipe down | Réduire le panneau inférieur. |
| Contact driver | Contacter le livreur affecté. |

## 14. États particuliers

### Chargement

Un indicateur de chargement est affiché pendant
l'initialisation de la carte et la récupération des données.

### Position indisponible

Lorsque la position du livreur n'est pas disponible,
un message informatif est affiché.

Message : `Location unavailable`.

Les informations géographiques déjà disponibles
restent consultables.

### ETA indisponible

Lorsque le système ne peut pas calculer une estimation
fiable, l'interface indique que l'ETA est indisponible.

Aucune estimation fictive n'est affichée.

### Livraison inaccessible

Lorsque la livraison n'existe pas, n'appartient pas
au client ou ne possède pas un statut autorisant le suivi,
le système refuse l'accès à ses données GPS.

## 15. Règles de gestion

| ID | Règle |
|---|---|
| RG-CLI06-01 | Seul un client authentifié peut accéder au suivi. |
| RG-CLI06-02 | Le client peut uniquement suivre ses propres livraisons. |
| RG-CLI06-03 | Le suivi est accessible uniquement pour les statuts Picking up et In transit. |
| RG-CLI06-04 | Seule la position du livreur affecté à la livraison peut être consultée. |
| RG-CLI06-05 | La position GPS est actualisée pendant les phases autorisées. |
| RG-CLI06-06 | L'itinéraire actif correspond au prochain point de la livraison. |
| RG-CLI06-07 | L'ETA est calculée et actualisée par le système. |
| RG-CLI06-08 | L'ETA ne modifie pas le créneau de disponibilité convenu. |
| RG-CLI06-09 | Les retards et arrivées anticipées prévisionnels sont signalés. |
| RG-CLI06-10 | Les adresses et informations des autres clients ne sont pas exposées. |
| RG-CLI06-11 | Une ancienne position GPS est explicitement identifiée. |
| RG-CLI06-12 | Aucun déplacement fictif du livreur ne doit être simulé. |
| RG-CLI06-13 | Une ancienne ETA ne doit pas être présentée comme actuelle. |
| RG-CLI06-14 | Le suivi GPS est interrompu lorsque la livraison atteint un état terminal. |
| RG-CLI06-15 | Le contact du livreur est limité aux phases autorisées. |
| RG-CLI06-16 | La géolocalisation du client n'est pas nécessaire. |
| RG-CLI06-17 | Le développement ou la réduction du panneau n'interrompt pas le suivi. |
| RG-CLI06-18 | Les autorisations d'accès aux données GPS sont vérifiées côté serveur. |

## 16. Maquettes

### CLI-06-A — Picking up

![CLI-06-A - Live Tracking Picking Up](CLI06-A/CLI06-A.svg)

### CLI-06-B — In transit

![CLI-06-B - Live Tracking In Transit](CLI06-B/CLI06-B.svg)

### CLI-06-B — Collapsed Bottom Sheet

![CLI-06-B - Collapsed View](CLI06-B/collapsed.svg)

Les cartes représentées dans les maquettes sont schématiques.

Les positions, itinéraires, distances et estimations
sont fictifs et servent uniquement à illustrer
le fonctionnement attendu de l'interface.

## 17. Points à préciser

- Fournisseur cartographique.
- Service de calcul des itinéraires.
- Algorithme de calcul de l'ETA.
- Fréquence d'actualisation des positions GPS.
- Seuil d'ancienneté d'une position GPS.
- Stratégie de reconnexion.
- Gestion des retards et des arrivées anticipées.
- Confidentialité des itinéraires des tournées multi-colis.
- Politique de conservation des données GPS.

## 18. Interfaces associées

- CLI-02 : New Delivery.
- CLI-05 : Delivery Details.
- CLI-08 : Notifications.