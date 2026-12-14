# ADM-02 — Supervision en temps réel (Live Operations)

## 1. Objectif

Permettre à l'administrateur de localiser les livreurs actifs, de suivre
les étapes de chaque tournée et de comprendre comment le système traite
les incidents et les retards prévus.

## 2. Acteur

Administrateur authentifié (ADMIN).

## 3. Composants de l'interface

| Composant | Fonction |
|---|---|
| En-tête de supervision | Affiche les nombres de livreurs actifs, de livraisons en cours et de retards prévus, ainsi que l'heure de la dernière actualisation GPS. |
| Recherche | Retrouve un livreur ou une référence de livraison. |
| Filtres | Limitent l'affichage par véhicule, activité et type d'alerte. |
| Carte | Localise les livreurs, les points d'enlèvement et de remise, les incidents et les retards. |
| Commandes de carte | Permettent de zoomer, de dézoomer et de recentrer la carte. |
| Légende | Associe chaque livreur à une couleur et explique les symboles. |
| Panneau latéral | Présente les informations de l'élément sélectionné sans quitter la carte. |

## 4. Fonctionnement

### ADM-02-A — Vue d'ensemble

L'administrateur ouvre `Live Operations` depuis la barre latérale ou
le bouton `Open Live Operations` du [tableau de bord](../ADM01/README.md).
Le 13 décembre 2026 à 10 h 12, quatre livreurs assurent cinq livraisons.
Une livraison présente un retard prévisionnel.

La couleur relie chaque livreur aux étapes de sa tournée. Dans la maquette,
Youssef apparaît en bleu, Sara en violet, Anas en turquoise et Hiba en brun.

| Repère | Signification |
|---|---|
| Flèche | Position GPS du livreur. |
| Carré avec la lettre P | Enlèvement (`Pickup`). |
| Cercle avec la lettre D | Remise (`Drop-off`). |
| Numéro après la lettre | Rang de l'opération dans la tournée, à partir de 1. |
| Fond gris et contour de couleur | Étape terminée de la tournée correspondante. |
| Point d'exclamation rouge | Incident géolocalisé. |
| Badge orange | Retard estimé en minutes au-delà de la fin du créneau. |

Chaque sélection ouvre le panneau correspondant. La croix ferme le
panneau et permet de poursuivre la consultation de la carte.

### ADM-02-B — Livreur et tournée

La sélection d'un livreur met en évidence sa tournée et atténue les
autres marqueurs de livreurs et d'étapes. Les tirets indiquent le trajet
parcouru, le trait continu mène au prochain arrêt et les pointillés
indiquent la suite du parcours.

Le panneau présente l'identité, la disponibilité et le véhicule du livreur,
la progression de sa tournée, la distance restante et les livraisons associées.
Youssef Alaoui a effectué deux des quatre étapes de la tournée `RT-038`.
Il lui reste 21 km à parcourir.

| Étape | Opération | Livraison | Lieu | Heure réelle ou estimée |
|---|---|---|---|---|
| P1 | Enlèvement | #DLV-00124 | Hay Riad | 09 h 50 |
| P2 | Enlèvement | #DLV-00125 | Agdal | 10 h 08 |
| D3 | Remise | #DLV-00125 | Technopolis | ETA 10 h 58 |
| D4 | Remise | #DLV-00124 | Salé | ETA 11 h 14 |

### ADM-02-C — Incident et traitement automatique

La sélection du marqueur rouge ou du lien `View incident on map` depuis
ADM-01 ouvre la chronologie de l'incident. Pour la panne `INC-014`,
le panneau distingue la réaffectation informatique du transfert du colis.

| Heure | Événement |
|---|---|
| 09 h 56 | Omar Idrissi signale une panne à Hay Riad. |
| 09 h 57 | Le système réaffecte la livraison #DLV-00123 à Sara Amrani. |
| 09 h 58 | Le système recalcule les deux tournées concernées. |
| 10 h 10 | Sara confirme la réception physique du colis. |
| 10 h 11 | La livraison reprend avec Sara. Le système informe le client de la nouvelle ETA. |

### ADM-02-D — Point d'enlèvement ou de remise

La sélection d'un point affiche la référence et le statut de la livraison,
l'adresse, le créneau, l'heure d'arrivée estimée (ETA), le livreur et le
rang de l'étape. Le panneau indique l'expéditeur pour un enlèvement et
le destinataire pour une remise.

La maquette illustre le premier arrêt d'Anas Berrada sur la tournée
`RT-042`. Il doit récupérer le colis `#DLV-00122` auprès d'Adam Saidi
à Rabat. L'arrivée prévue à 10 h 22 respecte le créneau de 10 h 15 à 10 h 45.

### ADM-02-E — Retard prévu

La sélection du badge `+8 min` affiche le trajet vers la remise, le créneau
convenu, la nouvelle ETA et les informations de notification du client.
Pour `#DLV-00123`, l'arrivée prévue à 10 h 38 dépasse de huit minutes la
fin du créneau de 10 h 00 à 10 h 30. Le lien `View incident INC-014`
permet de consulter la panne associée dans ADM-02-C.

## 5. Règles de gestion

- Une livraison en cours est au statut `Picking up` ou `In transit`.
  Un livreur peut transporter plusieurs colis simultanément.
- Pour chaque colis, l'enlèvement précède la remise. La numérotation
  suit l'ordre des opérations de toute la tournée.
- Une position GPS ancienne doit être signalée comme telle. Une ETA
  obsolète ne doit pas être présentée comme actuelle.
- Le système actualise les ETA sans déplacer les créneaux de 30 minutes.
  Un retard prévu ne modifie pas le statut métier de la livraison.
- Après une réaffectation, la livraison d'un colis déjà récupéré ne
  reprend qu'après confirmation de son transfert physique.
- Le lien `View delivery` ouvre la fiche de la livraison concernée dans
  ADM-03. La consultation ne modifie aucun événement métier.
- Le système assure les affectations et les réoptimisations sans
  validation de l'administrateur.

## 6. Maquettes

### ADM-02-A — Vue d'ensemble

![Carte des livreurs et des étapes par tournée](ADM02-A/ADM02-A.svg)

### ADM-02-B — Livreur et tournée

![Tournée de Youssef Alaoui et ordre des quatre étapes](ADM02-B/ADM02-B.svg)

### ADM-02-C — Incident

![Panne à Hay Riad et chronologie du transfert](ADM02-C/ADM02-C.svg)

### ADM-02-D — Point d'enlèvement

![Enlèvement à Rabat et créneau de disponibilité](ADM02-D/ADM02-D.svg)

### ADM-02-E — Retard prévu

![Retard de huit minutes et nouvelle heure de remise](ADM02-E/ADM02-E.svg)
