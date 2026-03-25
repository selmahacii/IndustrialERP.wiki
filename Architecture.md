#  Architecture Technique

Cette section détaille les choix technologiques et la structure interne d'Industrial ERP.

## 🛠️ Stack Technologique

Le projet est construit sur une stack moderne favorisant la performance et la productivité :

- **Frontend** : [Next.js](https://nextjs.org/) (Version 15+) avec App Router.
- **Styling** : [Tailwind CSS](https://tailwindcss.com/) & [shadcn/ui](https://ui.shadcn.com/) pour des composants UI premium.
- **Langage** : [TypeScript](https://www.typescriptlang.org/) pour une robustesse et une sécurité de typage maximales.
- **Base de Données** : [Prisma ORM](https://www.prisma.io/) avec **SQLite** (configurable vers PostgreSQL).
- **Audit** : Système d'audit maison intégré via `src/lib/audit-service.ts`.
- **Composants Dynamiques** : [Framer Motion](https://www.framer.com/motion/) pour les animations et [Lucide React](https://lucide.dev/) pour les icônes.

##  Modèle de Données (ERD)

Le schéma Prisma définit une structure de données complexe couvrant tous les aspects métiers :

```mermaid
erDiagram
    User ||--o{ AuditLog : "crée"
    User ||--o{ Transaction : "effectue"
    User ||--o{ WorkOrder : "crée"
    
    Employee ||--o| User : "est"
    Employee ||--o{ TimeEntry : "a"
    Employee ||--o{ Payroll : "reçoit"
    Employee ||--o{ WorkOrder : "assigné à"
    
    Category ||--o{ Product : "contient"
    Product ||--o| Inventory : "possède"
    Product ||--o{ InventoryMovement : "enregistre"
    Product ||--o{ BOM : "défini par"
    Product ||--o{ WorkOrder : "produit par"
    
    BOM ||--o{ BOMComponent : "contient"
    BOMComponent }|--|| Product : "référence"
    
    WorkOrder ||--o{ WorkOrderStep : "possède"
    WorkOrder ||--o{ WorkOrderItem : "consomme/produit"
    WorkOrderItem }|--|| Product : "référence"
    
    Account ||--o{ Transaction : "mappé à"
    Account ||--o{ JournalLine : "mappé à"
    JournalEntry ||--o{ JournalLine : "contient"
    
    Supplier ||--o{ PurchaseOrder : "fournit"
    PurchaseOrder ||--o{ PurchaseOrderLine : "contient"
```

## 🛡️ Système d'Audit

Chaque action critique (création, modification, suppression, approbation) est enregistrée via le `AuditService`. Ce service capture :
- L'ID de l'utilisateur.
- L'action effectuée (`CREATE`, `UPDATE`, `DELETE`, etc.).
- Le type et l'ID de l'entité concernée.
- Les anciennes et les nouvelles valeurs (au format JSON).
- Les métadonnées système (Adresse IP, User Agent).

## Structure du Projet

```text
INDUSTRIALERP/
├── prisma/             # Définition du schéma de la BDD et migrations
├── src/                # Code source de l'application
│   ├── app/            # Pages (React Server Components), Layouts et API Routes
│   ├── components/     # Bibliothèque de composants UI (Reusable components)
│   ├── hooks/          # Custom hooks React
│   ├── lib/            # Logique métier, Services (Audit, DB, Utils)
├── public/             # Fichiers statiques (images, polices)
└── docs/               # Documentation wiki du projet
```
