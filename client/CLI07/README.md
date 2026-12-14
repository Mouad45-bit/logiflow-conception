# CLI-07 — Annulation d'une livraison (Delivery Cancellation)

## 1. Objectif

Permettre au client d'annuler une livraison avant le début de l'enlèvement.
Le client choisit un motif, vérifie la référence de la livraison et confirme
explicitement sa décision.

## 2. Acteur

Client authentifié (`CLIENT`) propriétaire de la livraison.

## 3. Point d'entrée

Le bouton `Cancel delivery` de [CLI-05 — Delivery Details](../CLI05/README.md)
ouvre le formulaire d'annulation de la livraison consultée.

La barre de navigation principale est masquée pendant le parcours.

## 4. Conditions d'annulation

| Statut | Annulation | Situation |
|---|---|---|
| Pending | Oui | La livraison attend l'affectation d'un livreur. |
| Scheduled | Oui | Le livreur est affecté et l'enlèvement n'a pas commencé. |
| Picking up | Non | Le livreur est déjà en route vers le point d'enlèvement. |
| In transit | Non | Le livreur a récupéré le colis. |
| Delivered | Non | Le destinataire a reçu le colis. |
| Cancelled | Non | La livraison est déjà annulée. |
| Failed | Non | La livraison a échoué. |

Le serveur vérifie les droits du client et le statut courant au moment
de la confirmation. Une livraison peut avoir changé de statut depuis
l'ouverture du formulaire.

## 5. CLI-07-A — Cancellation Reason

| Composant | Fonction |
|---|---|
| Header | Flèche de retour et titre `Cancel delivery`. |
| Delivery reference | Référence, statut, trajet et prix de la livraison. |
| Why are you cancelling? | Liste de motifs à choix unique. |
| Additional details | Champ de texte libre limité à 500 caractères. |
| Cancellation is final | Avertissement sur le caractère définitif de l'annulation. |
| Continue | Ouvre la fenêtre de confirmation. |
| Keep delivery | Retourne au détail de la livraison sans la modifier. |

### Motifs proposés

| Libellé | Signification |
|---|---|
| I no longer need this delivery | Le client n'a plus besoin de la livraison. |
| Incorrect delivery information | Des informations de livraison sont incorrectes. |
| Change of plans | Le client a changé ses plans. |
| Delivery timing no longer works | Le créneau ne convient plus au client. |
| Other | Le client précise un autre motif dans le champ de texte. |

### Validation

À l'ouverture, aucun motif n'est sélectionné et `Continue` est désactivé.
La sélection d'un motif remplace la sélection précédente.

Pour `Other`, le champ `Additional details` devient obligatoire.
Une saisie composée uniquement d'espaces est invalide.
Pour les autres motifs, le commentaire reste facultatif.

La maquette illustre le formulaire après sélection de `Change of plans`.

## 6. CLI-07-B — Cancellation Confirmation

La fenêtre `Cancel this delivery?` apparaît au-dessus du formulaire.
Elle rappelle la référence, le motif choisi et le caractère irréversible
de l'action.

| Action | Comportement |
|---|---|
| Confirm cancellation | Envoie la demande d'annulation et désactive le bouton pendant le traitement. |
| Keep delivery | Ferme la fenêtre et conserve le motif et le commentaire dans le formulaire. |

Tant que le client n'a pas confirmé, la livraison reste inchangée.

## 7. CLI-07-C — Cancellation Success

Après confirmation du succès par le serveur, l'écran affiche
`Delivery cancelled`, la référence, le statut `Cancelled` et le motif retenu.

La livraison reste consultable dans l'historique. Si le client change
d'avis, il doit créer une nouvelle livraison depuis CLI-02.

## 8. Navigation

| Depuis | Action | Destination |
|---|---|---|
| CLI-05 | Cancel delivery | CLI-07-A |
| CLI-07-A | Flèche de retour ou Keep delivery | CLI-05 |
| CLI-07-A | Continue | CLI-07-B |
| CLI-07-B | Keep delivery | CLI-07-A avec la saisie conservée |
| CLI-07-B | Confirm cancellation, après succès | CLI-07-C |
| CLI-07-C | View delivery ou flèche de retour | CLI-05 avec le statut Cancelled |
| CLI-07-C | My deliveries | CLI-04 avec la liste actualisée |

## 9. Gestion des erreurs

| Situation | Comportement attendu |
|---|---|
| Motif absent ou commentaire obligatoire vide | Maintenir le bouton Continue désactivé. |
| Passage à Picking up pendant la confirmation | Refuser l'annulation, expliquer le changement et actualiser le statut. |
| Livraison déjà annulée | Afficher le statut actuel sans enregistrer une seconde annulation. |
| Accès refusé | Interrompre le parcours sans exposer les informations de la livraison. |
| Réponse du serveur perdue après confirmation | Vérifier le statut avant de proposer un nouvel essai. |
| Échec confirmé de la demande | Conserver la saisie et permettre un nouvel essai si le statut l'autorise. |

## 10. Règles de gestion

| Référence | Règle |
|---|---|
| RG-CLI07-01 | Seul le client propriétaire peut annuler sa livraison depuis CLI-07. |
| RG-CLI07-02 | Seuls les statuts Pending et Scheduled autorisent l'annulation. |
| RG-CLI07-03 | Le client doit sélectionner exactement un motif. |
| RG-CLI07-04 | Le motif Other exige un commentaire non vide après suppression des espaces en début et en fin de saisie. |
| RG-CLI07-05 | Le commentaire ne peut pas dépasser 500 caractères. |
| RG-CLI07-06 | Seule une confirmation explicite déclenche la demande. |
| RG-CLI07-07 | Le serveur contrôle les droits et le statut avant d'enregistrer l'annulation. |
| RG-CLI07-08 | Plusieurs soumissions de la même demande ne doivent produire qu'une seule annulation. |
| RG-CLI07-09 | L'écran de réussite ne s'affiche qu'après confirmation du serveur. |
| RG-CLI07-10 | Une livraison annulée reste consultable et ne peut pas être réactivée depuis CLI-07. |

## 11. Maquettes

### CLI-07-A — Cancellation Reason

![CLI-07-A - Choix du motif](CLI07-A/CLI07-A.svg)

### CLI-07-B — Cancellation Confirmation

![CLI-07-B - Confirmation de l'annulation](CLI07-B/CLI07-B.svg)

### CLI-07-C — Cancellation Success

![CLI-07-C - Livraison annulée](CLI07-C/CLI07-C.svg)

Les trois maquettes illustrent la même livraison fictive `#DLV-00127`.
Le montant de 65,00 MAD correspond au prix de la livraison.

## 12. Points à préciser

- Frais éventuels et modalités de remboursement selon le statut.
- Notification du livreur et mise à jour de sa tournée pour une livraison planifiée.
- Présence du motif et du commentaire dans le détail d'une livraison annulée.

## 13. Interfaces associées

- [CLI-02 — New Delivery](../CLI02/README.md)
- [CLI-04 — My Deliveries](../CLI04/README.md)
- [CLI-05 — Delivery Details](../CLI05/README.md)
