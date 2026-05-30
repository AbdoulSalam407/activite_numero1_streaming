# Guide de Test - Application Émissions Streaming

## 📋 Checklist de Test

### 1. Test de démarrage

- [ ] Application lance sans erreur
- [ ] Page d'accueil s'affiche correctement
- [ ] AppBar ambre avec titre est visible
- [ ] Barre de navigation inférieure est visible

### 2. Test de la grille réactive

- [ ] La grille affiche 6 émissions
- [ ] Les émissions sont disposées dans une grille réactive
- [ ] Les espaces entre les cartes sont cohérents (12px)
- [ ] La largeur des éléments est optimale (150px)

**Test de responsive :**

1. Lancez l'application en mode portrait
2. Vérifiez que ~2-3 émissions sont affichées par ligne
3. Basculez en mode paysage
4. Vérifiez que plus d'émissions sont affichées par ligne

### 3. Test des cartes d'émission

Pour chaque carte, vérifiez :

- [ ] L'image s'affiche (ou le placeholder gris si non disponible)
- [ ] Le nom de l'émission s'affiche
- [ ] La chaîne radio s'affiche
- [ ] La couleur blanche du texte zone
- [ ] L'ombre de la carte est visible
- [ ] Les coins sont arrondis

### 4. Test de la navigation

1. **Clic sur une émission**
   - [ ] Clic sur une émission ouvre la page de détails
   - [ ] L'image effectue une animation Hero (transition fluide)
   - [ ] La page de détails affiche l'information correcte
   - [ ] Le titre et la chaîne radio correspondent

2. **Retour à la liste**
   - [ ] Clic sur la flèche retour revient à la page d'accueil
   - [ ] L'animation Hero fonctionne en inverse
   - [ ] La grille est toujours intacte

### 5. Test de la page de détails

Pour chaque émission détails, vérifiez :

- [ ] L'image en header avec animation Hero
- [ ] Le titre de l'émission
- [ ] Le nom de la chaîne
- [ ] Barre de titre avec gradient purple
- [ ] Liste des diffusions affichée correctement

### 6. Test des diffusions aléatoires

- [ ] 5 diffusions sont générées et affichées
- [ ] Chaque diffusion a un titre ("Diffusion 1" à "Diffusion 5")
- [ ] Les dates sont formatées (YYYY-MM-DD)
- [ ] Les durées sont aléatoires (entre 30 et 150 minutes)
- [ ] Les diffusions sont triées par date décroissante
- [ ] L'icône de volume est visible pour chaque diffusion

**Test de régénération :**

1. Ouvrez une page de détails
2. Notez les dates des diffusions
3. Effectuez un hot reload (appuyez sur 'r' dans le terminal)
4. Ouvrez une autre page de détails
5. Les dates/durées doivent être différentes

### 7. Test de la barre de navigation

- [ ] 3 boutons : Accueil, Recherche, Profil
- [ ] Chaque bouton a une icône appropriée
- [ ] Le bouton actif est surligné

### 8. Test de gestion d'erreurs

1. **Image manquante**
   - [ ] Supprimez ou renommez un fichier image
   - [ ] L'application affiche un icône placeholder gris
   - [ ] Aucune erreur n'est affichée

### 9. Test de performance

- [ ] La grille se charge rapidement
- [ ] Les animations Hero sont fluides
- [ ] Pas de lag lors du scroll
- [ ] Pas de lag lors de la navigation

### 10. Test des données mockées

Vérifiez les 6 émissions mockées :

1. "Documentaires" - Radio 4
2. "Tendances Mode" - Radio 3
3. "Enquêtes Criminelles" - Radio 2
4. "Match de Foot" - Radio 5
5. "Streaming Météo" - Radio 1
6. "Que des news" - Radio 4

## 🧪 Test avec Flutter DevTools

### Lancer DevTools

```bash
flutter pub global activate devtools
devtools
```

Puis ouvrez DevTools dans votre navigateur.

### Inspections

1. **Widget Inspector** : Inspectez l'arborescence des widgets
2. **Performance** : Analysez les performances de l'application
3. **Console** : Vérifiez les logs et erreurs

## 🔍 Cas de test manuels

### Cas 1 : Flux de navigation complet

```
1. Lancez l'application
   → Vérifiez que la grille s'affiche

2. Cliquez sur "Documentaires"
   → Animation Hero fonctionne
   → Page de détails s'affiche
   → Vérifiez les données

3. Cliquez sur le bouton retour
   → Retour à la grille

4. Cliquez sur "Match de Foot"
   → Navigation fonctionne correctement

5. Retour à la grille
   → L'app fonctionne comme attendu
```

### Cas 2 : Test responsive

```
1. Lancez l'application en portrait
   → ~2-3 émissions par ligne

2. Basculez en paysage
   → ~4-5 émissions par ligne

3. Testez sur différentes tailles d'écran
   → Grille s'adapte correctement
```

### Cas 3 : Test d'aléatoire

```
1. Ouvrez détails d'une émission
   → Notez les diffusions

2. Effectuez hot reload (r)
   → Ouvrez une autre émission
   → Les données sont différentes

3. Retournez à la première émission
   → Les données restent identiques (consistent)
```

## 📊 Rapport de test

Utilisez le modèle suivant pour documenter vos tests :

```markdown
## Test Report - [Date]

### Environment

- Flutter SDK: [version]
- Device/Emulator: [device name]
- OS: [Android/iOS version]

### Test Results

| #   | Test           | Status | Notes |
| --- | -------------- | ------ | ----- |
| 1   | App startup    | ✅/❌  |       |
| 2   | Grid display   | ✅/❌  |       |
| 3   | Navigation     | ✅/❌  |       |
| 4   | Hero animation | ✅/❌  |       |
| 5   | Data display   | ✅/❌  |       |
| ... | ...            | ...    | ...   |

### Issues Found

- Issue 1: [Description]
- Issue 2: [Description]

### Recommendations

- Recommendation 1
- Recommendation 2
```

## 🚨 Débogage

### Erreur : "Failed to load asset"

**Cause** : Fichier image manquant

**Solution** :

```bash
# Vérifiez les chemins dans emission_controller.dart
# Assurez-vous que les fichiers existent dans assets/images/
# Exécutez :
flutter pub get
flutter run
```

### Erreur : "No material widget found"

**Cause** : Manque d'import ou MaterialApp non trouvé

**Solution** :

```dart
// Vérifiez que main.dart contient :
import 'package:flutter/material.dart';

// Et que MonApplication hérite de StatelessWidget
```

### Hot Reload ne fonctionne pas

**Solution** :

```bash
# Effectuez un hot restart complet :
R  # (appuyez sur R au lieu de r)

# Ou relancez complètement :
flutter run
```

## ✅ Critères de validation

L'application est prête pour la remise quand :

- ✅ Grille réactive fonctionne correctement
- ✅ Navigation Hero fonctionne sans lag
- ✅ Données mockées sont correctes
- ✅ Pas d'erreur console
- ✅ Responsive design fonctionne en portrait et paysage
- ✅ Code suit l'architecture MVC
- ✅ Documentation est complète
- ✅ Tous les tests passent

---

**Notes** : Ces tests peuvent être exécutés manuellement. Pour une couverture plus complète, considérez l'ajout de tests unitaires et d'intégration.
