# CLI-02 — Création d'une livraison (New Delivery)

## 1. Objectif

Permettre au client de renseigner les informations nécessaires
à une demande de livraison afin que le système vérifie sa
faisabilité et calcule son prix avant confirmation.

## 2. Acteur

Client authentifié (CLIENT).

## 3. Point d'entrée

Bouton `Create delivery` depuis l'interface CLI-01 (Home).

## 4. Organisation de l'interface

Le formulaire est organisé en trois étapes successives :

| Référence | Interface | Description |
|---|---|---|
| CLI-02-A | Pickup information | Informations d'enlèvement. |
| CLI-02-B | Drop-off information | Informations de remise. |
| CLI-02-C | Package information | Caractéristiques du colis. |

Un indicateur de progression permet de distinguer les étapes
terminées, l'étape actuelle et les étapes restantes.

La barre de navigation principale est masquée pendant
le processus de création.

## 5. CLI-02-A — Pickup information

### Données saisies

| Champ | Obligatoire |
|---|---|
| Sender name | Oui |
| Phone number | Oui |
| Pickup address | Oui |
| Pickup date | Oui |
| Pickup time | Oui |
| Pickup instructions | Non |

### Fonctionnement

- Le nom de l'expéditeur est prérempli avec celui du client
  et reste modifiable.
- L'adresse peut être recherchée ou sélectionnée sur une carte.
- Le système conserve l'adresse et ses coordonnées géographiques.
- Le client sélectionne une date et une heure d'enlèvement.
- Le système calcule automatiquement le créneau de disponibilité.
- Le bouton `Continue` valide les données et ouvre CLI-02-B.

### Maquette

![CLI-02-A - Pickup Information](CLI02-A/CLI02-A.svg)

## 6. CLI-02-B — Drop-off information

### Données saisies

| Champ | Obligatoire |
|---|---|
| Recipient name | Oui |
| Phone number | Oui |
| Drop-off address | Oui |
| Drop-off date | Oui |
| Drop-off time | Oui |
| Drop-off instructions | Non |

### Fonctionnement

- Le client renseigne les informations du destinataire.
- L'adresse peut être recherchée ou sélectionnée sur une carte.
- Le système conserve l'adresse et ses coordonnées géographiques.
- Le client sélectionne une date et une heure de remise.
- Le système calcule automatiquement le créneau de disponibilité.
- Le bouton `Back` redirige vers CLI-02-A.
- Le bouton `Continue` valide les données et ouvre CLI-02-C.

### Maquette

![CLI-02-B - Drop-off Information](CLI02-B/CLI02-B.svg)

## 7. CLI-02-C — Package information

### Données saisies

| Champ | Type | Obligatoire |
|---|---|---|
| Package category | Liste déroulante | Oui |
| Description | Texte | Oui |
| Weight | Nombre (kg) | Oui |
| Length | Nombre (cm) | Oui |
| Width | Nombre (cm) | Oui |
| Height | Nombre (cm) | Oui |
| Fragile package | Booléen | Oui |
| Special instructions | Texte | Non |

### Fonctionnement

- Le client renseigne la nature et les caractéristiques du colis.
- Une illustration facilite la compréhension des dimensions.
- Un bouton de type switch permet d'indiquer si le colis est fragile.
- Le bouton `Back` redirige vers CLI-02-B.
- Le bouton `Calculate price` déclenche la validation globale,
  la vérification de faisabilité et le calcul du prix.
- En cas de succès, le client est redirigé vers CLI-03
  (Review & Confirmation).
- En cas d'échec, un message explicite est affiché.

### Maquette

![CLI-02-C - Package Information](CLI02-C/CLI02-C.svg)

## 8. Gestion des disponibilités

Les créneaux d'enlèvement et de remise ont une durée fixe
de 30 minutes, centrée sur l'heure sélectionnée par le client.

- Début du créneau = heure sélectionnée - 15 minutes.
- Fin du créneau = heure sélectionnée + 15 minutes.

Exemple :

| Heure sélectionnée | Créneau calculé |
|---|---|
| 10:00 | 09:45 - 10:15 |
| 14:00 | 13:45 - 14:15 |

La durée du créneau n'est pas modifiable par le client.

## 9. Navigation et abandon du formulaire

| Action | Comportement |
|---|---|
| Continue | Valider l'étape actuelle et passer à la suivante. |
| Back | Revenir à l'étape précédente sans perdre les données. |
| Calculate price | Vérifier la faisabilité et calculer le prix. |
| Close (X) | Abandonner entièrement le formulaire. |

Le bouton `Close` est disponible sur les trois étapes.

Une boîte de dialogue demande la confirmation de l'abandon :

- `Keep editing` : poursuivre la saisie.
- `Discard` : supprimer les données saisies et revenir à CLI-01.

Les boutons de navigation sont textuels, sans flèches.

## 10. Règles de gestion

| ID | Règle |
|---|---|
| RG-CLI02-01 | Seul un client authentifié peut accéder au formulaire. |
| RG-CLI02-02 | Tous les champs obligatoires doivent être renseignés. |
| RG-CLI02-03 | Les adresses source et destination doivent être géolocalisées. |
| RG-CLI02-04 | Chaque créneau de disponibilité dure exactement 30 minutes. |
| RG-CLI02-05 | Le créneau d'enlèvement ne peut pas commencer dans le passé. |
| RG-CLI02-06 | Les créneaux doivent être compatibles avec le temps de trajet. |
| RG-CLI02-07 | Le poids et les dimensions doivent être strictement positifs. |
| RG-CLI02-08 | Le colis doit respecter les contraintes de transport autorisées. |
| RG-CLI02-09 | Les données saisies sont conservées entre les étapes. |
| RG-CLI02-10 | L'abandon du formulaire nécessite une confirmation. |
| RG-CLI02-11 | Toute modification affectant le prix nécessite un nouveau calcul. |
| RG-CLI02-12 | Aucune commande n'est créée avant sa confirmation dans CLI-03. |

## 11. Points à préciser

- Catégories de colis autorisées.
- Limites de poids et de dimensions.
- Formule de tarification.
- Critères détaillés de faisabilité logistique.

## 12. Interfaces associées

- CLI-01 : Home.
- CLI-03 : Review & Confirmation.