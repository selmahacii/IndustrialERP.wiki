    #  Modules Fonctionnels

Cette section décrit les quatre modules clés au cœur du système Industrial ERP.

##  Inventaire (Inventory)

Le module Inventaire permet une gestion granulaire des ressources et produits.

- **Produits** : Gestion multi-catégories (`Matière Première`, `Encours`, `Produit Fini`, `Consommable`). Chaque produit a ses propres Unités de Mesure (UDM), Prix Unitaire et Coût de Revient.
- **Mouvements de Stocks** : Enregistrement de chaque entrée (`IN`), sortie (`OUT`), transfert (`TRANSFER`) et ajustement (`ADJUSTMENT`). Chaque mouvement est horodaté et associé à un utilisateur.
- **Alertes de Niveaux** : Surveillance des niveaux de stock minimum et maximum pour déclencher des alertes automatiques.
- **BOM (Bill of Materials)** : Définition des nomenclatures avec versionnage, listant tous les composants nécessaires à la fabrication d'un produit fini.

##  Production

Le moteur de production gère le cycle de vie complet de la transformation.

- **Bons de Travail (Work Orders)** : Créés manuellement ou via les besoins de stock, les WO suivent la progression de la production.
- **Étapes de Travail (Work Order Steps)** : Chaque WO peut être découpé en étapes avec temps estimé versus temps réel.
- **Consommation de Ressources** : En temps réel, le système déduit les matières premières de l'inventaire (`INPUT`) et injecte les produits finis (`OUTPUT`) après validation de la qualité.
- **Priorité & Planification** : Ordonnancement des ordres de production par priorité (`BASSE`, `MOYENNE`, `HAUTE`, `URGENTE`).

##  Finance

Le module Finance garantit la santé économique et la conformité.

- **Plan Comptable** : Structure arborescente de comptes (`ACTIF`, `PASSIF`, `CAPITAUX PROPRES`, `REVENUS`, `DÉPENSES`).
- **Transactions & Journal** : Enregistrements comptables à double entrée (Débit/Crédit).
- **Réconciliation** : Système pour approuver, rejeter ou réconcilier les transactions financières.
- **Gestion des Fournisseurs** : Base de données des fournisseurs avec suivi des commandes d'achat (`Purchase Orders`).

## Ressources Humaines (HR)

Optimisation de la main-d'œuvre et conformité sociale.

- **Gestion des Employés** : Dossiers complets incluant poste, département, salaire et coordonnées bancaires.
- **Pointage & Présence** : Suivi des entrées/sorties quotidiennes, heures supplémentaires et motifs d'absence.
- **Gestion de la Paie** : Calcul automatique des salaires nets basé sur le salaire de base, les primes et les retenues.
- **Organisation** : Structure par départements (Production, Entrepôt, Finance, RH, Ventes, Logistique, etc.).

##  Notifications & Alertes

Un système de notification centralisé informe les utilisateurs des évènements critiques :
- Alertes de stock bas.
- Retards de production.
- Transactions financières en attente d'approbation.
- Notifications RH (absences, bulletins de paie prêts).
