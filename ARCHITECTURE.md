# Schéma Architectural MVC

## Diagramme de flux des données

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Application (main.dart)                      │
│  - Crée instance de EmissionController                              │
│  - Initialise la MaterialApp                                        │
│  - Lance HomePage                                                    │
└───────────────────────────┬─────────────────────────────────────────┘
                            │
                            ▼
        ┌───────────────────────────────────────┐
        │         VUE (Presentation Layer)       │
        │                                        │
        │  ┌─────────────────────────────────┐  │
        │  │      HomePage                   │  │
        │  │  - Reçoit: EmissionController   │  │
        │  │  - Affiche: Grille d'émissions  │  │
        │  │  - Action: onEmissionTap()      │  │
        │  └──────────────┬──────────────────┘  │
        │                 │                      │
        │                 ▼                      │
        │  ┌─────────────────────────────────┐  │
        │  │    GrilleEmissions              │  │
        │  │  - Reçoit: List<Emission>       │  │
        │  │  - Affiche: ResponsiveGridList  │  │
        │  │  - Callback: onEmissionTap()    │  │
        │  └─────────────────────────────────┘  │
        │                                        │
        │  ┌─────────────────────────────────┐  │
        │  │    CarteEmission                │  │
        │  │  - Reçoit: Emission             │  │
        │  │  - Affiche: Card + Hero Image   │  │
        │  │  - Callback: onTap()            │  │
        │  └─────────────────────────────────┘  │
        │                                        │
        │  ┌─────────────────────────────────┐  │
        │  │      DetailPage                 │  │
        │  │  - Reçoit: Emission, Controller │  │
        │  │  - Affiche: Détails + Diffusions│  │
        │  │  - Navigation: Retour           │  │
        │  └─────────────────────────────────┘  │
        │                                        │
        └───────────────┬────────────────────────┘
                        │ Appelle
                        ▼
    ┌──────────────────────────────────────────────┐
    │   CONTRÔLEUR (Business Logic Layer)          │
    │                                              │
    │  ┌──────────────────────────────────────┐   │
    │  │  EmissionController                  │   │
    │  │  ─────────────────────────────────   │   │
    │  │  - loadEmissions()                   │   │
    │  │    └─> appelle Modèle                │   │
    │  │    └─> remplit _emissions            │   │
    │  │                                      │   │
    │  │  - getEmissions()                    │   │
    │  │    └─> retourne List<Emission>      │   │
    │  │                                      │   │
    │  │  - onEmissionSelected(id)            │   │
    │  │    └─> retourne Emission sélectionnée│   │
    │  │                                      │   │
    │  │  - generateDiffusions(count)         │   │
    │  │    └─> appelle DiffusionService      │   │
    │  │    └─> retourne List<Diffusion>     │   │
    │  └──────────────┬───────────────────────┘   │
    │                 │ Utilise                     │
    │                 ▼                             │
    │  ┌──────────────────────────────────────┐   │
    │  │  DiffusionService                    │   │
    │  │  ─────────────────────────────────   │   │
    │  │  - generateRandomDiffusions(count)   │   │
    │  │    └─> Crée Diffusions aléatoires   │   │
    │  │    └─> Trie par date décroissante    │   │
    │  └──────────────────────────────────────┘   │
    │                 │ Crée                        │
    │                 ▼                             │
    └──────────────┬───────────────────────────────┘
                   │
                   ▼
    ┌──────────────────────────────────────────────┐
    │    MODÈLE (Data & Business Logic)            │
    │                                              │
    │  ┌──────────────────────────────────────┐   │
    │  │  Emission                            │   │
    │  │  ─────────────────────────────────   │   │
    │  │  - id: String                        │   │
    │  │  - nom: String                       │   │
    │  │  - chaineRadio: String               │   │
    │  │  - imagePath: String                 │   │
    │  └──────────────────────────────────────┘   │
    │                                              │
    │  ┌──────────────────────────────────────┐   │
    │  │  Diffusion                           │   │
    │  │  ─────────────────────────────────   │   │
    │  │  - id: String                        │   │
    │  │  - titre: String                     │   │
    │  │  - date: DateTime                    │   │
    │  │  - duree: String                     │   │
    │  │                                      │   │
    │  │  Methods:                            │   │
    │  │  - getFormattedDate()                │   │
    │  └──────────────────────────────────────┘   │
    │                                              │
    │  ┌──────────────────────────────────────┐   │
    │  │  DiffusionService (Utility)          │   │
    │  │  ─────────────────────────────────   │   │
    │  │  - generateRandomDiffusions()        │   │
    │  │  - Random date generation            │   │
    │  └──────────────────────────────────────┘   │
    │                                              │
    └──────────────────────────────────────────────┘
```

## Flux d'interaction utilisateur

### 1. Démarrage de l'application

```
main()
  ↓
MonApplication (StatelessWidget)
  ├─ Crée EmissionController
  ├─ Initialise MaterialApp
  └─ Lance HomePage(controller)
```

### 2. Affichage de la page d'accueil

```
HomePage.initState()
  ├─ controller.loadEmissions()
  │   └─ Charge 6 émissions mockées dans _emissions
  └─ build()
      └─ Crée GrilleEmissions(emissions, onTap)
```

### 3. Clic sur une émission

```
Utilisateur clique sur CarteEmission
  ↓
onTap() déclenché
  ↓
HomePage._onEmissionTap(emission)
  ├─ Navigator.push()
  └─ Ouvre DetailPage(emission, controller, tagStream)
```

### 4. Affichage de la page de détails

```
DetailPage.build()
  ├─ controller.generateDiffusions(5)
  │   └─ Crée 5 diffusions avec dates/durées aléatoires
  ├─ Affiche image avec animation Hero
  ├─ Affiche titre + chaîne
  └─ Affiche liste des diffusions
```

### 5. Retour à la page d'accueil

```
Utilisateur clique sur flèche retour
  ↓
Navigator.pop(context)
  ↓
Retour à HomePage
```

## Flux de données (Unidirectionnel)

```
MODÈLE (données)
    ↓
    ├─ Emission.dart → données d'émission
    ├─ Diffusion.dart → données de diffusion
    └─ DiffusionService.dart → logique de génération

    ↓

CONTRÔLEUR (coordination)
    ↓
    └─ EmissionController.dart
        ├─ loadEmissions() → remplît liste
        ├─ getEmissions() → expose données
        └─ generateDiffusions() → crée données

    ↓

VUE (affichage)
    ↓
    ├─ HomePage.dart → reçoit données du contrôleur
    ├─ DetailPage.dart → reçoit une Emission
    ├─ CarteEmission.dart → reçoit une Emission
    └─ GrilleEmissions.dart → reçoit List<Emission>
```

## Avantages de cette architecture

| Avantage                           | Description                                                                  |
| ---------------------------------- | ---------------------------------------------------------------------------- |
| **Séparation des responsabilités** | Chaque couche a un rôle unique et bien défini                                |
| **Testabilité**                    | Les modèles et contrôleurs peuvent être testés indépendamment                |
| **Réutilisabilité**                | Les widgets sont faciles à réutiliser dans d'autres contextes                |
| **Maintenabilité**                 | Les modifications sont localisées à une seule couche                         |
| **Scalabilité**                    | Facile d'ajouter de nouvelles fonctionnalités sans modifier le code existant |
| **Pas d'état global**              | Pas de dépendances cachées entre les composants                              |

## Amélioration possible : Provider Pattern

Pour une gestion d'état plus robuste, on pourrait ajouter Provider :

```dart
ChangeNotifierProvider<EmissionController>(
  create: (_) => EmissionController()..loadEmissions(),
  child: HomePage(),
)
```

Cela permettrait une réactivité automatique aux changements de données.
