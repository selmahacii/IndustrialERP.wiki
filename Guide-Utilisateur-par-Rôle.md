#  Guide Utilisateur par Rôle

Cette section détaille les permissions et les responsabilités pour chaque rôle utilisateur au sein d'Industrial ERP.

##  Rôles et Permissions

Le système offre des contrôles d'accès basés sur les rôles (RBAC) pour garantir que chaque utilisateur ne voit que les données pertinentes à sa fonction.

| Rôle | Description | Responsabilités |
|------|-------------|-----------------|
| **ADMIN** | Administrateur Système | Gestion des utilisateurs, rôles, paramètres globaux et journaux d'audit complets. |
| **MANAGER** | Directeur des Opérations | Vue d'ensemble de tous les modules, approbation des changements critiques. |
| **ACCOUNTANT** | Comptable | Gestion des transactions, du plan comptable et de la réconciliation. |
| **WAREHOUSE_MANAGER** | Gestionnaire de l'Entrepôt | Validation des réceptions/sorties de stock, alertes de bas niveau. |
| **PRODUCTION_MANAGER** | Responsable de la Production | Création et ordonnancement des Bons de Travail (Work Orders). |
| **HR_MANAGER** | Responsable des RH | Gestion des employés, de la paie et de la présence. |
| **EMPLOYEE** | Opérateur | Pointage (TimeEntry), mise à jour des étapes de production. |

---

##  Actions Courantes

###  Créer un Bon de Travail (Work Order)
*Utilisateurs autorisés : PRODUCTION_MANAGER, ADMIN*
1. Accédez au module **Production**.
2. Cliquez sur **Nouveau Bon de Travail**.
3. Sélectionnez le produit, la quantité et la priorité.
4. Validez pour enregistrer au statut `DRAFT`.
5. Passez le statut à `IN_PROGRESS` pour commencer la production.

### Enregistrer un Mouvement de Stock (Stock In/Out)
*Utilisateurs autorisés : WAREHOUSE_MANAGER, ADMIN*
1. Accédez au module **Inventaire**.
2. Recherchez le produit concerné.
3. Cliquez sur **Ajuster Stock** ou **Entrée Stock**.
4. Spécifiez la quantité et la raison (Achat, Ajustement, etc.).
5. Sauvegardez pour mettre à jour les niveaux et enregistrer l'action dans le journal d'audit.

###  Créer une Transaction Financière
*Utilisateurs autorisés : ACCOUNTANT, ADMIN*
1. Accédez au module **Finance**.
2. Cliquez sur **Nouvelle Transaction**.
3. Choisissez le compte affecté (Débit/Crédit), le montant et la date.
4. Une fois validée, la transaction affecte instantanément le bilan du compte.

###  Pointage Quotidien (Clock In / Out)
*Utilisateurs autorisés : TOUS*
1. Dans le Dashboard, utilisez le bouton **Pointer Arrivée**.
2. Le système enregistre l'heure exacte.
3. En fin de journée, utilisez **Pointer Départ**.
4. Ces données serviront ensuite à générer les fiches de paie.

---

##  Bonnes Pratiques

- **Audit** : Ne partagez jamais vos identifiants ! Chaque action est tracée avec votre ID utilisateur.
- **Validation** : Vérifiez toujours les quantités avant de confirmer un mouvement de stock car l'impact est immédiat sur les calculs de production (BOM).
- **Format JSON** : Si vous travaillez sur les paramètres avancés, respectez le format JSON pour éviter les erreurs système.
