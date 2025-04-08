Ce sont des choix techniques sous-optimaux ou obsolètes, qui peuvent ralentir le développement futur.

### 1. Utilisation de JavaScript au lieu de TypeScript

* Problème : Le typage dynamique de JavaScript expose l’application à des erreurs difficilement détectables à l’avance (ex: erreurs de type, de propriétés manquantes...).

* Amélioration : TypeScript permet un typage statique, améliore l’autocomplétion, la documentation implicite du code et réduit drastiquement les bugs.

* Importance : Plus le projet grandit, plus TypeScript devient indispensable pour la maintenance.

### 2. Gestion manuelle du routing (navigation)

* Problème : Le code utilise une implémentation maison au lieu de tirer parti d’outils comme expo-router.

* Amélioration : expo-router permet une navigation basée sur la structure de fichiers (file-based routing), réduisant le boilerplate et rendant l’architecture plus claire.

* Importance : Meilleure évolutivité, cohérence et lisibilité du code.

### 3. Gestion des formulaires avec useState

* Problème : Utiliser des useState individuels pour chaque champ rend la logique verbeuse et difficile à maintenir.

* Amélioration : Des bibliothèques comme react-hook-form ou formik permettent une gestion centralisée, plus propre et performante.

* Importance : Diminue la complexité du code, évite les bugs et facilite la réutilisabilité.
