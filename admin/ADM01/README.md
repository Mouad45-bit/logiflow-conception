# ADM-01 — Tableau de bord administrateur (Dashboard)

## 1. Objectif

Permettre à l'administrateur de suivre le volume et les résultats des
livraisons sur une période donnée, de repérer les retards prévus et de
consulter le traitement automatique des incidents en cours.

## 2. Acteur

Administrateur authentifié (ADMIN).

## 3. Composants de l'interface

| Composant | Description |
|---|---|
| Header | Identité LogiFlow, fil d'Ariane, date et heure, notifications et menu du compte. |
| Sidebar | Accès à Dashboard, Live Operations, Deliveries et Users. |
| Sélecteur de période | Choix des dates de création des livraisons à analyser. |
| Cartes de synthèse | Total deliveries, Delivered, Success rate et Cancelled. |
| Delivery volume | Nombre de livraisons créées chaque jour de la période. |
| Delivery status | Répartition des livraisons par statut et accès à la liste détaillée. |
| Right now | Livraisons en cours, livreurs disponibles et retards prévus à l'heure indiquée. |
| Alerts and recent incidents | Alertes, incidents récents et dernières actions du système. |

## 4. Fonctionnement

### Consultation des résultats sur une période

Le changement de période actualise les quatre cartes de synthèse et les
deux graphiques. Le bouton `View all` ouvre la liste des livraisons
(ADM-03) pour la période sélectionnée.

Du 7 au 13 décembre 2026, la maquette présente 100 livraisons créées.
Parmi elles, 84 ont été livrées et 4 ont échoué. Le taux de réussite
est donc de **95,5 %** (84 sur 88). Les 4 annulations et les 8 livraisons
sans résultat définitif sont exclues de ce calcul.

### Supervision en temps réel

À 10 h 12, le bloc `Right now` indique 5 livraisons en cours,
2 livreurs disponibles et 1 retard prévu. Le bouton
`Open Live Operations` ouvre la carte de supervision (ADM-02-A).

### Consultation d'un incident

À 09 h 56, un livreur signale une panne à Hay Riad. Le système réaffecte
automatiquement la livraison `#DLV-00123` et recalcule les tournées.
Le colis ayant déjà été récupéré, la livraison reprend après confirmation
du transfert physique à 10 h 10.

Le système informe le client à 10 h 11 de la nouvelle heure d'arrivée
estimée à 10 h 38, soit 8 minutes après la fin du créneau de 10 h 00
à 10 h 30. Le lien `View incident on map` ouvre la fiche de l'incident
sur la carte (ADM-02-C).

## 5. Règles de gestion

- Chaque livraison créée pendant la période compte une seule fois dans
  le total et figure sous son dernier statut métier connu.
- La somme des volumes journaliers et celle des effectifs par statut
  doivent chacune correspondre au total des livraisons.
- Le taux de réussite se calcule sur les seuls statuts `Delivered` et
  `Failed`. En l'absence de tentative terminée, le taux est indisponible.
- Les indicateurs instantanés et les alertes sont indépendants de la
  période sélectionnée.
- Les livraisons en cours regroupent les statuts `Picking up` et
  `In transit`. Un retard prévu ne change ni le statut de la livraison
  ni le créneau convenu.
- L'administrateur consulte les opérations en lecture seule. Les
  réaffectations et les réoptimisations ne nécessitent pas sa validation.

## 6. Maquette

![ADM-01 — Tableau de bord administrateur](ADM01.svg)
