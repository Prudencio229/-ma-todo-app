# Ma Todo — Application de gestion des tâches

Ma Todo est une mini-application web responsive qui permet d'organiser ses tâches quotidiennes. Elle fonctionne directement dans le navigateur, sans serveur ni installation.

## Fonctionnalités

- Ajouter une tâche.
- Marquer une tâche comme terminée ou à faire.
- Supprimer une tâche individuellement.
- Filtrer les tâches : toutes, à faire ou terminées.
- Supprimer toutes les tâches terminées.
- Sauvegarder automatiquement les tâches dans le navigateur avec `localStorage`.
- Interface responsive en français.

## Technologies utilisées

- HTML5 pour la structure.
- CSS3 pour le design responsive.
- JavaScript natif pour les interactions.
- `localStorage` pour la sauvegarde locale.

## Lancer le projet en local

1. Téléchargez ou clonez ce dépôt.
2. Ouvrez le dossier du projet.
3. Double-cliquez sur `index.html` ou ouvrez-le dans un navigateur.

Aucun outil de compilation n'est nécessaire.

## Déploiement avec GitHub Pages

1. Créez un dépôt GitHub, par exemple `ma-todo-app`.
2. Ajoutez les fichiers `index.html`, `style.css` et `app.js` à la racine du dépôt (ainsi que ce README et `SPEC.md`).
3. Faites un commit et poussez les fichiers sur la branche `main`.
4. Dans GitHub, ouvrez **Settings → Pages**.
5. Dans **Build and deployment**, choisissez **Deploy from a branch**.
6. Sélectionnez la branche **main** et le dossier **/(root)**, puis cliquez sur **Save**.
7. Après quelques instants, GitHub affichera l'adresse publique de votre application dans la section Pages.

L'adresse sera généralement de la forme `https://VOTRE-NOM.github.io/ma-todo-app/`.

## Utilisation

Saisissez une tâche dans le champ, puis cliquez sur **Ajouter**. Cochez la case pour la terminer. Utilisez les filtres pour afficher les tâches souhaitées.

## Limites connues

Les tâches sont sauvegardées uniquement dans le navigateur et sur l'appareil utilisé. Elles ne sont pas synchronisées entre plusieurs appareils et peuvent disparaître si les données du navigateur sont effacées.

## Auteur

Projet réalisé dans le cadre du Studio de projet final — Création et déploiement avec l'IA.
