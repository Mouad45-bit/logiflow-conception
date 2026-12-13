# CLI-04 — Mes livraisons (My Deliveries)

## 1. Objectif

Permettre au client de consulter l'ensemble de ses livraisons,
de rechercher une commande, de filtrer les résultats
et d'accéder aux informations détaillées de chaque livraison.

## 2. Acteur

Client authentifié (CLIENT).

## 3. Points d'entrée

| Action | Destination |
|---|---|
| Deliveries depuis la barre de navigation | Onglet All |
| View all depuis Active deliveries (CLI-01) | Onglet Active |
| View all depuis Recent deliveries (CLI-01) | Onglet History |

## 4. Composants de l'interface

| Composant | Description |
|---|---|
| Header | Logo LogiFlow et accès aux notifications. |
| Search bar | Recherche d'une livraison. |
| Filters | Accès au panneau de filtrage avancé. |
| Tabs | Onglets All, Active et History. |
| Results | Nombre de résultats et ordre de tri. |
| Delivery cards | Liste défilable des livraisons. |
| Navigation bar | Home, Deliveries et Account. |

L'en-tête et la barre de navigation restent fixes.
La liste des livraisons est défilable verticalement.

L'onglet Deliveries est sélectionné dans la barre
de navigation principale.

## 5. Organisation des livraisons

Les livraisons sont réparties en trois onglets.

| Onglet | Description |
|---|---|
| All | Ensemble des livraisons créées par le client. |
| Active | Livraisons dont le cycle de vie n'est pas terminé. |
| History | Livraisons terminées, annulées ou définitivement échouées. |

L'onglet All est sélectionné par défaut lorsque le client
accède à l'interface depuis la barre de navigation.

## 6. Cartes de livraison

Chaque livraison est représentée par une carte disposant
de deux états : Collapsed et Expanded.

### État Collapsed

La carte affiche les informations essentielles :

- Référence de la livraison.
- Statut actuel.
- Adresse d'enlèvement et adresse de remise.
- Date et heure d'enlèvement.
- Chevron de développement.

### État Expanded

La carte affiche des informations complémentaires :

- Référence et statut de la livraison.
- Adresse d'enlèvement.
- Créneau de disponibilité pour l'enlèvement.
- Adresse de remise.
- Créneau de disponibilité pour la remise.
- Prix total de la livraison en MAD.
- Bouton `View delivery`.
- Chevron de réduction.

### Fonctionnement

- Toutes les cartes sont initialement réduites.
- Le client peut développer ou réduire chaque carte.
- Plusieurs cartes peuvent être développées simultanément.
- Le chevron est aligné horizontalement avec le statut.
- Le bouton `View delivery` ouvre CLI-05 (Delivery Details).

Aucune donnée métier n'est modifiée lors du développement
ou de la réduction d'une carte.

## 7. Recherche

La barre de recherche permet de retrouver une livraison
à partir des informations suivantes :

- Référence de la livraison.
- Adresse d'enlèvement.
- Adresse de remise.

La recherche est insensible à la casse et accepte
les correspondances partielles.

Les résultats sont actualisés selon la recherche saisie,
l'onglet sélectionné et les filtres appliqués.

## 8. Filtrage avancé

Le bouton situé à droite de la barre de recherche
ouvre un panneau de filtrage de type Bottom Sheet.

L'interface principale devient temporairement inactive
pendant l'affichage du panneau.

### Delivery status

Le client peut sélectionner un ou plusieurs statuts.

- All statuses.
- Pending.
- Scheduled.
- Picking up.
- In transit.
- Delivered.
- Cancelled.
- Failed.

L'option `All statuses` désactive le filtrage par statut.

### Date range

Le client peut sélectionner une période.

| Option | Description |
|---|---|
| All time | Aucune restriction temporelle. |
| Last 7 days | Livraisons créées durant les sept derniers jours. |
| Last 30 days | Livraisons créées durant les trente derniers jours. |
| Custom range | Période personnalisée. |

La sélection de `Custom range` affiche deux champs
supplémentaires : From et To.

Le filtrage temporel porte sur la date de création
de la livraison et non sur sa date d'enlèvement.

### Sort by

| Option | Description |
|---|---|
| Most recent | Date de création décroissante. |
| Oldest first | Date de création croissante. |

L'ordre Most recent est sélectionné par défaut.

| Action | Comportement |
|---|---|
| Reset | Réinitialiser les critères du panneau. |
| Apply filters | Appliquer les critères et fermer le panneau. |
| Swipe down | Fermer le panneau sans appliquer les modifications. |
| Tap outside | Fermer le panneau sans appliquer les modifications. |

Les filtres peuvent être combinés entre eux,
avec la recherche et avec l'onglet sélectionné.

## 9. Statuts des livraisons

| Statut | Description | Catégorie |
|---|---|---|
| Pending | Livraison créée, en attente d'affectation. | Active |
| Scheduled | Livraison planifiée. | Active |
| Picking up | Livreur en route vers l'adresse d'enlèvement. | Active |
| In transit | Colis récupéré et en cours d'acheminement. | Active |
| Delivered | Livraison terminée avec succès. | History |
| Cancelled | Livraison annulée. | History |
| Failed | Livraison définitivement échouée. | History |

Les statuts sont accompagnés de couleurs permettant
de distinguer leur nature.

| Couleur | Signification |
|---|---|
| Orange | Livraison en attente ou planifiée. |
| Bleu | Livraison en cours d'exécution. |
| Vert | Livraison terminée avec succès. |
| Rouge | Livraison annulée ou échouée. |

La liste des statuts et leur correspondance avec les états
métier seront finalisées lors de la spécification
du cycle de vie de la livraison.

## 10. États particuliers

### Aucune livraison

Lorsque le client ne possède aucune livraison,
un message informatif est affiché.

Message : `No deliveries yet`.

### Aucun résultat

Lorsque la recherche ou les filtres ne retournent
aucune livraison, un message informatif est affiché.

Message : `No deliveries found`.

Le client peut modifier sa recherche ou ses filtres.

### Chargement

Un indicateur de chargement est affiché pendant
la récupération des données.

Les livraisons sont chargées progressivement
afin de ne pas récupérer tout l'historique simultanément.

### Erreur

En cas d'erreur de récupération des livraisons,
un message explicite est affiché.

Le client peut relancer le chargement.

## 11. Navigation

| Action | Destination ou comportement |
|---|---|
| Home | CLI-01 — Accueil. |
| Deliveries | CLI-04 — Mes livraisons. |
| Account | CLI-09 — Compte client. |
| Notifications | CLI-08 — Notifications. |
| Chevron | Développer ou réduire une carte. |
| View delivery | CLI-05 — Détail de la livraison. |
| Filters | Ouvrir le panneau de filtrage avancé. |

Les actions de suivi GPS et d'annulation ne sont pas
directement disponibles depuis CLI-04.

Elles sont accessibles depuis le détail de la livraison,
selon son état et les règles métier applicables.

## 12. Règles de gestion

| ID | Règle |
|---|---|
| RG-CLI04-01 | Seul un client authentifié peut accéder à l'interface. |
| RG-CLI04-02 | Le client consulte uniquement ses propres livraisons. |
| RG-CLI04-03 | Seules les livraisons effectivement créées sont affichées. |
| RG-CLI04-04 | Les livraisons sont triées par date de création décroissante par défaut. |
| RG-CLI04-05 | La recherche accepte les correspondances partielles et ignore la casse. |
| RG-CLI04-06 | La recherche, les filtres et les onglets peuvent être combinés. |
| RG-CLI04-07 | Plusieurs statuts peuvent être sélectionnés simultanément. |
| RG-CLI04-08 | La date de début d'une période personnalisée ne peut pas dépasser sa date de fin. |
| RG-CLI04-09 | Le développement d'une carte ne modifie aucune donnée métier. |
| RG-CLI04-10 | Les livraisons sont chargées progressivement. |
| RG-CLI04-11 | Le statut affiché correspond au dernier état connu de la livraison. |
| RG-CLI04-12 | Le nombre de résultats correspond aux critères appliqués. |
| RG-CLI04-13 | Le bouton View delivery ouvre le détail de la livraison sélectionnée. |
| RG-CLI04-14 | Un message informatif est affiché en l'absence de résultats. |
| RG-CLI04-15 | Aucune livraison ne peut être annulée directement depuis CLI-04. |

## 13. Maquettes

### Liste des livraisons

![CLI-04 - My Deliveries](CLI04.svg)

### Panneau de filtrage avancé

![CLI-04 - Advanced Filters](filters.svg)

## 14. Points à préciser

- Liste définitive des statuts métier.
- Correspondance entre les états métier et les statuts affichés.
- Nombre de livraisons chargées par page.
- Stratégie d'actualisation des statuts.

## 15. Interfaces associées

- CLI-01 : Home.
- CLI-05 : Delivery Details.
- CLI-06 : Live Tracking.
- CLI-07 : Delivery Cancellation.
- CLI-08 : Notifications.
- CLI-09 : Account.