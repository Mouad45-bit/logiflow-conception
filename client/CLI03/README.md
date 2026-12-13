# CLI-03 — Récapitulatif et confirmation (Review & Confirmation)

## 1. Objectif

Permettre au client de vérifier les informations de sa demande
de livraison, de consulter le prix calculé par le système
et de confirmer ou d'abandonner sa commande.

## 2. Acteur

Client authentifié (CLIENT).

## 3. Point d'entrée

Bouton `Calculate price` depuis CLI-02-C (Package information),
après validation des données, vérification de la faisabilité
et calcul du prix.

## 4. Composants de l'interface

| Composant | Description |
|---|---|
| Header | Titre New delivery et bouton de fermeture (X). |
| Progress indicator | Les trois étapes de saisie sont terminées. |
| Pickup information | Récapitulatif des informations d'enlèvement. |
| Drop-off information | Récapitulatif des informations de remise. |
| Package information | Récapitulatif des caractéristiques du colis. |
| Delivery price | Prix total calculé par le système, en MAD. |
| Footer | Boutons Back et Confirm delivery. |

La barre de navigation principale reste masquée.

## 5. Fonctionnement

### Récapitulatif des informations

Les informations saisies dans CLI-02 sont réparties
dans trois cartes :

- Pickup information.
- Drop-off information.
- Package information.

Chaque carte dispose de deux états :

- **Collapsed :** affichage des informations essentielles.
- **Expanded :** affichage de toutes les informations saisies.

Un bouton chevron permet de développer ou de réduire
chaque carte sans quitter l'interface.

### Modification des informations

Chaque carte dispose d'un bouton `Edit` permettant
de revenir directement à l'étape correspondante.

| Carte | Interface de modification |
|---|---|
| Pickup information | CLI-02-A |
| Drop-off information | CLI-02-B |
| Package information | CLI-02-C |

Les informations des autres étapes sont conservées.

Toute modification nécessite une nouvelle validation.
Si elle affecte la tarification ou la faisabilité,
le système effectue les vérifications et calculs nécessaires
avant de permettre la confirmation.

### Présentation du prix

Le système affiche le prix total de la livraison en MAD,
calculé à partir des informations validées.

Le prix ne peut pas être modifié directement par le client.

La formule de tarification sera définie séparément.

### Confirmation de la livraison

Le bouton `Confirm delivery` permet au client d'accepter
le prix proposé et de confirmer sa demande.

Le système :

1. Vérifie une dernière fois la validité de la demande.
2. Vérifie la validité du prix proposé.
3. Crée officiellement la livraison.
4. Attribue une référence unique à la livraison.
5. Affiche la boîte de dialogue de confirmation réussie.

En cas d'échec, un message explicite est affiché
et les informations saisies sont conservées.

### Abandon de la demande

Le bouton `Close (X)` permet d'abandonner le processus
de création après confirmation du client.

- `Keep editing` : poursuivre le processus.
- `Discard` : supprimer les données saisies et revenir à CLI-01.

Aucune livraison n'est créée en cas d'abandon.

## 6. Boîte de dialogue de confirmation

Après la création réussie de la livraison, une boîte
de dialogue est affichée au-dessus de l'interface.

Elle contient :

- Une icône de succès.
- Le message `Delivery confirmed!`.
- Un message confirmant la création de la demande.
- La référence unique de la livraison.
- Le bouton `View delivery`.
- Le bouton `Back to home`.

L'interface située en arrière-plan devient inactive
pendant l'affichage de la boîte de dialogue.

| Action | Destination |
|---|---|
| View delivery | CLI-05 — Détail de la livraison. |
| Back to home | CLI-01 — Accueil client. |

La confirmation indique que la livraison a été créée,
sans garantir qu'un livreur lui a déjà été affecté.

## 7. Navigation

| Action | Comportement |
|---|---|
| Chevron | Développer ou réduire une carte. |
| Edit | Modifier les informations de la carte concernée. |
| Back | Revenir à CLI-02-C sans perdre les données. |
| Close (X) | Abandonner la demande après confirmation. |
| Confirm delivery | Accepter le prix et créer la livraison. |
| View delivery | Consulter la livraison créée. |
| Back to home | Retourner à l'accueil client. |

## 8. Règles de gestion

| ID | Règle |
|---|---|
| RG-CLI03-01 | Toutes les informations doivent être validées avant l'accès à CLI-03. |
| RG-CLI03-02 | Le prix est calculé exclusivement par le système. |
| RG-CLI03-03 | Les cartes peuvent être développées ou réduites sans modifier les données métier. |
| RG-CLI03-04 | Toute modification affectant le prix nécessite un nouveau calcul. |
| RG-CLI03-05 | La faisabilité doit être revérifiée lorsque les contraintes de livraison changent. |
| RG-CLI03-06 | La livraison est créée uniquement après confirmation explicite du client. |
| RG-CLI03-07 | Plusieurs clics sur Confirm delivery ne doivent pas créer plusieurs livraisons. |
| RG-CLI03-08 | Chaque livraison créée possède une référence unique. |
| RG-CLI03-09 | En cas d'échec, les informations saisies sont conservées. |
| RG-CLI03-10 | L'affectation d'un livreur intervient après la création de la livraison. |
| RG-CLI03-11 | L'abandon de la demande nécessite une confirmation. |
| RG-CLI03-12 | La boîte de dialogue de succès est affichée uniquement après la création effective de la livraison. |

## 9. Maquettes

### Récapitulatif et confirmation

![CLI-03 - Review and Confirmation](CLI03.svg)

### Boîte de dialogue de confirmation réussie

![CLI-03 - Delivery Confirmation Dialog](confirmation.svg)

## 10. Points à préciser

- Formule de tarification.
- Durée de validité du prix proposé.
- Modalités de paiement.
- Comportement en cas d'indisponibilité logistique.

## 11. Interfaces associées

- CLI-01 : Home.
- CLI-02-A : Pickup information.
- CLI-02-B : Drop-off information.
- CLI-02-C : Package information.
- CLI-05 : Delivery details.