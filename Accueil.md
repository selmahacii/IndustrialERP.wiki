# Industrial ERP - Wiki

Bienvenue dans la base de connaissances officielle du projet **Industrial ERP**. Ce système est une solution complète de planification des ressources d'entreprise (ERP) conçue spécifiquement pour le secteur industriel, permettant une gestion intégrée de la production, de l'inventaire, des finances et des ressources humaines.

##  Vue d'ensemble

Industrial ERP offre une interface moderne et intuitive pour centraliser toutes les opérations critiques d'une usine ou d'une unité de production. Le système est bâti sur une architecture robuste garantissant la traçabilité complète de chaque action via un système d'audit avancé.

### Objectifs Principaux
- **Traçabilité Totale** : Suivi de chaque mouvement de stock, transaction financière et étape de production.
- **Optimisation de la Production** : Gestion précise des Bons de Travail (Work Orders) et des Nomenclatures (BOM).
- **Intégrité Financière** : Comptabilité à double entrée et réconciliation bancaire.
- **Gestion du Capital Humain** : Suivi de la présence et gestion de la paie.

## Architecture Globale

Le projet utilise une architecture moderne basée sur **Next.js** et **Prisma**.

```mermaid
graph TD
    User((Utilisateur)) --> Dashboard[Dashboard Next.js]
    Dashboard --> Auth[Service d'Authentification]
    Dashboard --> Inventory[Module Inventaire]
    Dashboard --> Production[Module Production]
    Dashboard --> Finance[Module Finance]
    Dashboard --> HR[Module RH]
    
    subgraph "Infrastructure Core"
        Prisma[Prisma Client]
        SQLite[(Base de données SQLite)]
        Audit[Journal d'Audit]
    end
    
    Inventory & Production & Finance & HR --> Prisma
    Prisma --> SQLite
    Prisma -.-> Audit
```

## Sommaire de la Documentation

1. [**Modules Fonctionnels**](./Modules-Fonctionnels.md) : Détails sur l'Inventaire, la Production, la Finance et les RH.
2. [**Architecture Technique**](./Architecture-Technique.md) : Stack technologique, modèle de données et services core.
3. [**Installation et Configuration**](./Installation.md) : Guide pour déployer le projet localement ou en production.
4. [**Guide Utilisateur**](./Guide-Utilisateur.md) : Manuel d'utilisation par rôle (Admin, Manager, Comptable, etc.).
