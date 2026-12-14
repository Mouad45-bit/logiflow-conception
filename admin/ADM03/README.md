# ADM-03 — Consultation des livraisons (Deliveries)

## 1. Objectif

Permettre à l'administrateur de retrouver une livraison, de suivre sa
progression et de comprendre les événements qui ont conduit à son état
actuel, y compris les incidents et les réaffectations automatiques.

## 2. Acteur

Administrateur authentifié (ADMIN).

## 3. Composants de l'interface

| Composant | Fonction |
|---|---|
| Recherche | Retrouver une livraison par référence, client, livreur ou adresse. |
| Filtres rapides | Limiter les résultats par statut et période de création. |
| Advanced filters | Combiner les statuts avec une période, les villes de départ et d'arrivée, un livreur et un filtre d'alerte. |
| Tableau | Afficher la référence, le client, les lieux d'enlèvement et de remise, le livreur, le statut, le prix en MAD et la date de création. |
| Pagination | Afficher la plage de résultats, le total et le nombre de lignes par page. |
| Panneau latéral | Consulter la fiche et l'historique d'une livraison sans quitter la liste. |

## 4. Fonctionnement

### ADM-03-A — Liste des livraisons

L'administrateur ouvre `Deliveries` depuis la barre latérale. Le lien
`View all` du [tableau de bord](../ADM01/README.md) ouvre la même liste
en conservant la période de création sélectionnée.

Sans filtre, la maquette affiche les 8 premières livraisons sur 127,
réparties sur 16 pages. La flèche de la colonne `Created` indique un tri
de la plus récente à la plus ancienne. Une sélection de cet en-tête
inverse l'ordre du tri.

Le lien `View` ouvre la fiche de la ligne concernée. Un retard prévu
apparaît sous le statut, ce qui permet de repérer une livraison à risque
directement dans la liste.

### ADM-03-B — Filtres avancés

Le bouton `Advanced filters` ouvre une fenêtre modale. L'administrateur
peut sélectionner plusieurs statuts, définir une période de création,
préciser les villes d'enlèvement et de remise, choisir un livreur et
filtrer les alertes opérationnelles.

- `Apply filters` applique les critères et actualise le nombre de résultats.
- `Reset all` efface les critères dans la fenêtre.
- `Cancel` ou la croix ferme la fenêtre sans appliquer les changements.

### ADM-03-C — Détail d'une livraison

Le panneau identifie le client, l'expéditeur et le destinataire. Il
présente leurs coordonnées, les adresses, les créneaux convenus, les
caractéristiques du colis, le prix, le livreur affecté et sa tournée.
La croix ramène à la liste en conservant la recherche, les filtres,
le tri et la page courante.

Le lien `View delivery` de [Live Operations](../ADM02/README.md) ouvre
directement la fiche concernée. Dans l'autre sens, `View live GPS`
permet de retrouver le livreur affecté sur la carte.

#### Exemple de réaffectation après enlèvement

Pour `#DLV-00123`, Omar Idrissi récupère le colis à Témara à 09 h 32,
puis signale une panne à Hay Riad à 09 h 56. Le système réaffecte la
livraison à Sara Amrani à 09 h 57 et recalcule les tournées à 09 h 58.
Sara confirme la réception physique du colis à 10 h 10. La livraison
reprend à 10 h 11 sur la tournée `RT-041`.

La fiche conserve le statut `In transit`. L'arrivée estimée à 10 h 38
dépasse de huit minutes la fin du créneau de remise de 10 h 00 à 10 h 30.
L'historique déplié permet de distinguer la réaffectation, le transfert
physique et la reprise. Le bouton `Hide` réduit cette chronologie.

## 5. Règles de gestion

| Identifiant | Règle |
|---|---|
| RG-ADM03-01 | Les statuts sont `Pending`, `Scheduled`, `Picking up`, `In transit`, `Delivered`, `Cancelled` et `Failed`. |
| RG-ADM03-02 | Une livraison doit correspondre à l'un des statuts cochés et à chacun des autres critères renseignés. Sans statut coché, tous les statuts sont admis. |
| RG-ADM03-03 | La période porte sur la date de création. La date de début ne peut pas dépasser la date de fin. |
| RG-ADM03-04 | Le tableau et la fiche affichent le dernier état métier connu. Le livreur apparaît après affectation. |
| RG-ADM03-05 | Le suivi GPS est accessible uniquement pour les statuts `Picking up` et `In transit`, lorsque la position du livreur affecté est disponible. |
| RG-ADM03-06 | Une mise à jour de l'ETA ne modifie ni le créneau de 30 minutes ni le statut de la livraison. |
| RG-ADM03-07 | Après réaffectation d'un colis déjà récupéré, la reprise exige la confirmation du transfert physique. |
| RG-ADM03-08 | L'historique présente les événements métier du plus récent au plus ancien. Chaque réaffectation conserve la trace des affectations précédentes conformément au principe d'Event Sourcing. |
| RG-ADM03-09 | Les livraisons effectuées, annulées ou échouées restent consultables. |
| RG-ADM03-10 | La consultation est en lecture seule. L'administrateur ne peut ni annuler une livraison, ni changer son statut, ni modifier ses événements ou son affectation. |

## 6. Maquettes

### ADM-03-A — Liste des livraisons

![Tableau des livraisons avec recherche, tri et pagination](ADM03-A/ADM03-A.svg)

### ADM-03-B — Filtres avancés

![Fenêtre de filtrage par statut, période, villes, livreur et alerte](ADM03-B/ADM03-B.svg)

### ADM-03-C — Détail d'une livraison

![Fiche de la livraison DLV-00123 et historique de sa réaffectation](ADM03-C/ADM03-C.svg)
