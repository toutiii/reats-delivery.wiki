### 🧱 Dette technique

Ce sont des choix techniques sous-optimaux ou obsolètes, qui peuvent ralentir le développement futur.

#### 1. **Utilisation de JavaScript au lieu de TypeScript**
- **Problème** : Le typage dynamique de JavaScript expose l’application à des erreurs difficilement détectables à l’avance (ex: erreurs de type, de propriétés manquantes...).
- **Amélioration** : TypeScript permet un typage statique, améliore l’autocomplétion, la documentation implicite du code et réduit drastiquement les bugs.
- **Importance** : Plus le projet grandit, plus TypeScript devient indispensable pour la maintenance.

#### 2. **Gestion manuelle du routing (navigation)**
- **Problème** : Le code utilise une implémentation maison au lieu de tirer parti d’outils comme `expo-router`.
- **Amélioration** : `expo-router` permet une navigation basée sur la structure de fichiers (file-based routing), réduisant le boilerplate et rendant l’architecture plus claire.
- **Importance** : Meilleure évolutivité, cohérence et lisibilité du code.

#### 3. **Gestion des formulaires avec `useState`**
- **Problème** : Utiliser des `useState` individuels pour chaque champ rend la logique verbeuse et difficile à maintenir.
- **Amélioration** : Des bibliothèques comme `react-hook-form` ou `formik` permettent une gestion centralisée, plus propre et performante.
- **Importance** : Diminue la complexité du code, évite les bugs et facilite la réutilisabilité.

---

### 🛠️ Améliorations structurelles

Ces points concernent la qualité du code et l'architecture globale du projet.

#### 4. **Absence de librairie UI – Tout est fait à la main**
- **Problème** : Chaque composant d’interface est codé à la main, ce qui entraîne un manque de cohérence et une perte de temps.
- **Amélioration** : Intégrer une librairie comme `NativeWind`, `gluestack.io`, `React Native Paper` ou `Tamagui` permet d’uniformiser le design et d'accélérer le développement.
- **Importance** : Gain de temps, esthétique cohérente, meilleur UX.

#### 5. **Validation des inputs à la main**
- **Problème** : Implémenter manuellement la validation est verbeux, source d’erreurs et difficile à généraliser.
- **Amélioration** : Utiliser `Yup` (souvent couplé à `react-hook-form`) permet une validation déclarative, centralisée et facilement testable.
- **Importance** : Réduction des bugs et des duplications, meilleure maintenabilité.

#### 6. **Absence de gestion d'état global**
- **Problème** : Pas de système centralisé pour gérer l'état de l’application (auth, panier, etc.), ce qui mène à une logique dispersée et difficile à suivre.
- **Amélioration** : Utiliser `Redux Toolkit`, `Zustand`, `Jotai` ou `Recoil` permet de centraliser la logique métier.
- **Importance** : Améliore la lisibilité et la gestion des dépendances de composants.

---

### 🚀 Optimisations

Ici, on parle de performance et de maintenabilité à long terme.

#### 7. **Requêtes réseau écrites à la main**
- **Problème** : Les appels réseau sont faits manuellement (souvent avec `fetch`) sans gestion des erreurs, du cache ou des états de chargement.
- **Amélioration** : `RTK Query`, `React Query`, ou `SWR` permettent de gérer les appels API avec un cache natif, de la pagination, des mutations, etc.
- **Importance** : Diminue les duplications, améliore la fiabilité et booste les performances.

#### 8. **Refactorisation du design (non responsive, non accessible, désorganisé)**
- **Problème** : Le design semble fait sans système de style clair ni standard (taille, couleur, espacement, responsive...).
- **Amélioration** : Créer un design system ou utiliser une lib avec un thème configurable (tokens, dark/light mode, etc.).
- **Importance** : Améliore l’accessibilité, le rendu multi-écran, et l’image globale du produit.

#### 9. **Optimisation et refactorisation globale du code**
- **Problème** : Le code est probablement dupliqué, peu lisible, mal organisé.
- **Amélioration** : Refactorer en composants réutilisables, décomposer la logique métier, suivre les bonnes pratiques de structure de fichiers.
- **Importance** : Favorise la scalabilité et la rapidité de développement futur.