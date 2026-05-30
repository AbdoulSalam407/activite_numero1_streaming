# ⚡ Commandes essentielles

## 🚀 Démarrage rapide

```bash
# 1. Installer les dépendances
flutter pub get

# 2. Lancer l'application
flutter run

# 3. Code source accessible dans
lib/
```

## 🔥 Pendant le développement

```bash
# Hot Reload (rechargement rapide)
r

# Hot Restart (redémarrage complet)
R

# Analyser la qualité du code
flutter analyze

# Formater le code
flutter format lib/

# Exécuter les tests
flutter test
```

## 🧹 Maintenance

```bash
# Nettoyer le build
flutter clean

# Réinstaller les dépendances
flutter clean
flutter pub get

# Vérifier l'environnement Flutter
flutter doctor
```

## 📱 Sélectionner un appareil

```bash
# Lister les appareils disponibles
flutter devices

# Lancer sur un appareil spécifique
flutter run -d <device_id>
```

## 🎯 Approches de test

```bash
# Test unitaire
flutter test

# Test avec DevTools
devtools

# Exécuter sur le web
flutter run -d chrome

# Build APK (Android)
flutter build apk

# Build iOS
flutter build ios
```

## 📚 Documentation à consulter

- **Démarrage** → `GETTING_STARTED.md`
- **Architecture** → `ARCHITECTURE.md`
- **Test** → `TESTING.md`
- **Index complet** → `INDEX.md`
- **Ressources** → `CREDITS.md`

## 🐛 Déboguer

```bash
# Lancer avec logs détaillés
flutter run -v

# Ouvrir DevTools
flutter pub global activate devtools
devtools
```

## 📦 Préparer la remise

```bash
# 1. Nettoyer avant de packager
flutter clean

# 2. Ziper le projet
# Sélectionnez le dossier activite_numero1_streaming
# Clic droit → Envoyer vers → Dossier compressé

# 3. Vérifier que le ZIP contient:
# - lib/
# - test/
# - assets/
# - pubspec.yaml
# - README.md
# - ARCHITECTURE.md
# - Toute la documentation
```

---

**Prêt à coder ? Exécutez d'abord `flutter pub get` ! 🚀**
