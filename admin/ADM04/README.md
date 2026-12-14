# ADM-04 — Gestion des utilisateurs (Users)

## 1. Objectif

Permettre à l’administrateur de consulter les comptes clients et livreurs,
de gérer les profils professionnels des livreurs et de suspendre ou
rétablir l’accès à l’application mobile.

## 2. Acteur

Administrateur authentifié (ADMIN).

## 3. Composants de l’interface

La rubrique `Users` regroupe deux onglets. Dans la maquette, le premier
recense 46 clients et le second 12 livreurs.

| Composant | Clients (ADM-04-A) | Drivers (ADM-04-B) |
|---|---|---|
| Recherche | Nom, e-mail ou téléphone | Nom, e-mail, téléphone ou immatriculation |
| Filtres | Statut du compte et date d’inscription | Statut du compte, disponibilité et véhicule |
| Tableau | Identité, coordonnées, nombre de livraisons, date d’inscription et statut du compte | Identité, coordonnées, véhicule, disponibilité, activité, charge et statut du compte |
| Actions par ligne | `View`, `Suspend` ou `Reactivate` | `View`, `Edit`, `Suspend` ou `Reactivate` |
| Création | Inscription autonome sur l’application mobile | Bouton `Add driver` |

Chaque tableau indique le nombre de résultats et la plage affichée.
Les maquettes présentent huit lignes par page.

## 4. Fonctionnement

### Consultation d’un client — ADM-04-C

Le bouton `View` ouvre un panneau latéral avec l’identité, les coordonnées,
le statut du compte et la date d’inscription. La fiche distingue les
livraisons effectuées, ouvertes et annulées.

Sur les six livraisons de Mouad Fekkak, trois ont été effectuées, deux
restent ouvertes et une a été annulée. L’historique des annulations
indique la référence, la date, l’heure, le statut avant annulation et
le motif. Pour `#DLV-00127`, le client a choisi `Change of plans` alors
que la livraison était au statut `Pending`.

### Consultation d’un livreur — ADM-04-D

Le panneau présente le dépôt de rattachement, le véhicule, son
immatriculation, sa capacité de transport et la charge actuelle.
Il affiche aussi la progression de la tournée, les performances,
les livraisons récentes et les incidents associés.

La fiche de Youssef Alaoui distingue trois informations.

| Champ | Valeur | Signification |
|---|---|---|
| Account | Active | Le compte autorise l’accès à l’application. |
| Availability | Busy | Le livreur est occupé. |
| Activity | RT-038 | Le livreur a effectué deux des quatre étapes de sa tournée. |

Youssef transporte deux colis pour un poids total de 6,5 kg. Le lien
`Live Operations` ouvre sa tournée sur la [carte de supervision](../ADM02/README.md).
Dans les deux types de fiches, `View all` ouvre la [liste des livraisons](../ADM03/README.md)
filtrée sur l’utilisateur concerné. La croix ferme le panneau.

### Création et modification d’un livreur — ADM-04-E et ADM-04-G

`Add driver` ouvre un formulaire vide. L’administrateur renseigne les
informations suivantes.

- Prénom, nom, adresse e-mail et numéro de téléphone.
- Dépôt de rattachement et type de véhicule.
- Marque, modèle et immatriculation.
- Capacités maximales en poids (kg) et en volume (m³).

Après création du compte avec `Create driver`, le livreur reçoit une
invitation par e-mail pour configurer son accès.

Les actions `Edit` du tableau et `Edit driver` de la fiche ouvrent le même
formulaire prérempli. `Save changes` enregistre les modifications du profil.
La tournée en cours reste consultable.

### Suspension et réactivation — ADM-04-F et ADM-04-H

La fenêtre de confirmation identifie l’utilisateur et son rôle avant
tout changement d’accès. Le même mécanisme s’applique aux deux onglets.

| État initial | Action | Confirmation | Résultat |
|---|---|---|---|
| Active | Suspend | Suspend account | Le compte passe à `Suspended`. L’accès est bloqué jusqu’à réactivation. |
| Suspended | Reactivate | Reactivate account | Le compte repasse à `Active`. L’utilisateur retrouve son accès. |

Les maquettes illustrent la suspension de Salma El Fassi et la
réactivation de Mehdi Hilal. Dans les deux cas, `Cancel` ou la croix
ferme la fenêtre sans modifier le compte.

## 5. Règles de gestion

| Identifiant | Règle |
|---|---|
| RG-ADM04-01 | Le client crée son compte depuis l’application mobile. L’administrateur peut créer uniquement des comptes livreurs depuis cette interface. |
| RG-ADM04-02 | Aucun formulaire ni aucune fiche n’affiche de mot de passe existant. |
| RG-ADM04-03 | Le statut administratif du compte, la disponibilité opérationnelle et l’activité du livreur sont distincts. Un compte actif peut appartenir à un livreur hors ligne. |
| RG-ADM04-04 | La suspension et la réactivation exigent une confirmation explicite. Seule l’action compatible avec le statut actuel est proposée. |
| RG-ADM04-05 | Les changements d’accès conservent le compte et ses historiques. Aucune suppression définitive n’est proposée. |
| RG-ADM04-06 | La réactivation ne rend pas automatiquement le livreur disponible et ne lui affecte aucune livraison. |
| RG-ADM04-07 | La charge, la tournée et les performances sont consultables en lecture seule. Les affectations et les réaffectations restent automatiques. |

## 6. Maquettes

### ADM-04-A — Liste des clients

![Liste des clients](ADM04-A/ADM04-A.svg)

### ADM-04-B — Liste des livreurs

![Liste des livreurs](ADM04-B/ADM04-B.svg)

### ADM-04-C — Fiche client et historique des annulations

![Fiche client et historique des annulations](ADM04-C/ADM04-C.svg)

### ADM-04-D — Fiche livreur et performances

![Fiche livreur et performances](ADM04-D/ADM04-D.svg)

### ADM-04-E — Création d’un compte livreur

![Création d’un compte livreur](ADM04-E/ADM04-E.svg)

### ADM-04-F — Confirmation de suspension

![Confirmation de suspension](ADM04-F/ADM04-F.svg)

### ADM-04-G — Modification du profil livreur

![Modification du profil livreur](ADM04-G/ADM04-G.svg)

### ADM-04-H — Confirmation de réactivation

![Confirmation de réactivation](ADM04-H/ADM04-H.svg)
