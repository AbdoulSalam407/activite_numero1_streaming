# Guide de Démarrage Rapide

## ⚡ Démarrer en 5 minutes

### Étape 1 : Cloner/Ouvrir le projet

```bash
# Naviguez vers le dossier du projet
cd activite_numero1_streaming
```

### Étape 2 : Installer les dépendances

```bash
flutter pub get
```

Cela télécharge le package `responsive_grid` qui est nécessaire pour la grille réactive.

### Étape 3 : Lancer l'application

```bash
flutter run
```

L'application se lancera sur votre appareil/émulateur par défaut.

### Étape 4 : Interagir avec l'application

1. 📱 Vous voyez la page d'accueil avec une grille de 6 émissions
2. 👆 Cliquez sur une émission
3. 🎬 L'image effectue une animation Hero vers la page de détails
4. ↩️ Cliquez sur la flèche pour retourner

## 🎨 Ajouter vos propres images

1. Créez ou téléchargez 6 images (format JPG, PNG ou WebP)
2. Renommez-les selon :
   - `doc1.jpg` (Documentaires)
   - `mode.jpg` (Tendances Mode)
   - `enquete.jpg` (Enquêtes Criminelles)
   - `foot.jpg` (Match de Foot)
   - `meteo.jpg` (Streaming Météo)
   - `news.jpg` (Que des news)
3. Placez-les dans le dossier `assets/images/`
4. Hot reload l'application (appuyez `r` dans le terminal)

## 🔥 Hot Reload vs Hot Restart

### Hot Reload (Rapide)

```bash
r
```

- Recharge le code sans redémarrer l'app
- L'état de l'app est conservé
- Parfait pour les changements de UI

### Hot Restart (Complet)

```bash
R
```

- Redémarrage complet de l'app
- L'état est réinitialisé
- Nécessaire pour les changements de modèle

## 📂 Structure du projet

```
lib/
├── main.dart                    # Point d'entrée
├── models/                      # Données (pas de widgets)
│   ├── emission.dart
│   ├── diffusion.dart
│   └── diffusion_service.dart
├── controllers/                 # Logique (coordination)
│   └── emission_controller.dart
├── views/                       # Interface (widgets)
│   ├── home_page.dart
│   └── detail_page.dart
└── widgets/                     # Widgets réutilisables
    ├── carte_emission.dart
    └── grille_emissions.dart
```

## 🛠️ Commandes utiles

| Commande              | Description                     |
| --------------------- | ------------------------------- |
| `flutter run`         | Lancer l'app                    |
| `flutter pub get`     | Installer les dépendances       |
| `flutter clean`       | Nettoyer le build               |
| `flutter analyze`     | Vérifier la qualité du code     |
| `flutter format lib/` | Formater le code                |
| `flutter doctor`      | Vérifier l'installation Flutter |

## 🐛 Problèmes courants

### L'app se lance mais affiche un écran vide

```bash
# Effectuez un clean complet :
flutter clean
flutter pub get
flutter run
```

### Error: Could not find package 'responsive_grid'

```bash
# Réinstallez les dépendances :
flutter pub get
```

### Les images ne s'affichent pas

1. Vérifiez que les fichiers sont dans `assets/images/`
2. Vérifiez que le `pubspec.yaml` a `assets: - assets/images/`
3. Exécutez `flutter pub get`

### Le hot reload ne fonctionne pas

- Appuyez sur `R` au lieu de `r` pour un hot restart complet
- Relancez l'app : `flutter run`

## 📱 Tester sur différents appareils

### Android

```bash
flutter devices  # Voir les appareils disponibles
flutter run -d <device_id>  # Lancer sur un appareil spécifique
```

### iOS

```bash
flutter run -d "iPhone 14"  # Lancer sur simulateur iOS
```

### Web (optionnel)

```bash
flutter run -d chrome  # Lancer dans le navigateur
```

## 📚 Documentation complète

- **README.md** : Vue d'ensemble et fonctionnalités
- **ARCHITECTURE.md** : Diagramme MVC et flux de données
- **TESTING.md** : Guide complet de test
- **assets/images/README.md** : Instructions pour ajouter des images

## 🚀 Prochaines étapes

1. **Ajouter une recherche** : Ajouter une méthode `searchEmissions()` au contrôleur
2. **Ajouter des favoris** : Ajouter une liste de favoris au modèle
3. **Utiliser Provider** : Intégrer Provider pour une gestion d'état réactive
4. **Base de données** : Connecter à une base de données réelle
5. **API** : Récupérer les données depuis une API

## 💡 Conseils

- Utilisez les commentaires dans le code pour documenter votre logique
- Testez sur plusieurs tailles d'écran
- Gardez la séparation MVC stricte pour la maintenabilité
- Utilisez `const` pour les widgets statiques (performance)
- Profitez du hot reload pour des itérations rapides

## ❓ Questions fréquentes

**Q: Comment ajouter plus d'émissions ?**
A: Modifiez la liste dans `emission_controller.dart`, méthode `loadEmissions()`

**Q: Comment changer les couleurs ?**
A: Modifiez les thèmes dans `main.dart` ou directement dans chaque widget

**Q: Comment ajouter une nouvelle page ?**
A: Créez un fichier dans `views/`, puis naviguez avec `Navigator.push()`

**Q: L'app est lente, comment optimiser ?**
A: Utilisez `const` pour les widgets, profitez du lazy loading avec `ListView`

---

**Besoin d'aide ?** Consultez la documentation officielle Flutter : https://flutter.dev

**Bon développement ! 🎉**
