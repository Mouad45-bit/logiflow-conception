# CLI-01 — Accueil client (Home)

## 1. Objectif

Permettre au client d'accéder rapidement à la création d'une
commande de livraison, au suivi de ses livraisons actives
et à son historique récent.

## 2. Acteur

Client authentifié (CLIENT).

## 3. Composants de l'interface

| Composant | Description |
|---|---|
| Header | Logo LogiFlow et accès aux notifications. |
| Welcome | Message de bienvenue personnalisé. |
| New delivery | Accès au formulaire de création d'une livraison. |
| Active deliveries | Aperçu de deux livraisons actives au maximum. |
| Recent deliveries | Aperçu de la dernière livraison terminée. |
| Navigation bar | Accès à Home, Deliveries et Account. |

## 4. Fonctionnement

### Création d'une livraison

Le bouton `Create delivery` redirige le client vers le
formulaire de création d'une commande.

### Livraisons actives

L'interface affiche au maximum deux livraisons actives.

Chaque carte dispose de deux états :

- **Collapsed :** référence, statut et informations essentielles.
- **Expanded :** informations détaillées, adresses source et
  destination, créneaux de disponibilité et bouton `View delivery`.

Un bouton chevron permet de développer ou de réduire la carte
sans quitter l'interface d'accueil.

Le bouton `View all` redirige vers la liste des livraisons actives.

### Livraisons récentes

L'interface affiche uniquement la dernière livraison terminée.

Le bouton `View all` permet d'accéder à l'historique complet.

### Notifications

L'icône de notification située dans l'en-tête permet d'accéder
au centre de notifications.

## 5. Règles de gestion

- Le client consulte uniquement ses propres livraisons.
- Deux livraisons actives sont affichées au maximum.
- Une seule livraison récente est affichée.
- Les créneaux de disponibilité sont de 30 minutes (±15 min).
- Le développement ou la réduction d'une carte ne modifie
  aucune donnée métier.
- En l'absence de livraison, un message informatif est affiché.
- La création d'une livraison reste toujours accessible.

## 6. Maquette

![CLI-01 - Client Home Interface](CLI01.svg)