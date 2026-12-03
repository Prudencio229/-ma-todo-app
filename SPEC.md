# Spécification du projet — Ma Todo

## 1. Présentation

**Nom :** Ma Todo  
**Type :** Application web de gestion de tâches  
**Objectif :** Aider un utilisateur à noter, suivre et organiser ses tâches quotidiennes dans une interface simple.

## 2. Public cible

Toute personne souhaitant gérer une liste personnelle de tâches depuis un navigateur web.

## 3. Fonctionnalités attendues

| ID | Fonctionnalité | Description | Priorité |
|---|---|---|---|
| F01 | Ajouter une tâche | Saisir un texte et l'ajouter à la liste | Haute |
| F02 | Terminer une tâche | Cocher ou décocher une tâche | Haute |
| F03 | Supprimer une tâche | Retirer une tâche de la liste | Haute |
| F04 | Filtrer | Afficher toutes, les tâches actives ou terminées | Moyenne |
| F05 | Nettoyer | Supprimer toutes les tâches terminées | Moyenne |
| F06 | Persistance | Retrouver les tâches après rechargement | Haute |

## 4. Exigences non fonctionnelles

- Interface en français, claire et facile à utiliser.
- Adaptation aux écrans mobiles et ordinateurs.
- Fonctionnement dans les navigateurs modernes.
- Aucune inscription ni aucun compte requis.
- Données stockées localement dans le navigateur.

## 5. Technologies

HTML5, CSS3 et JavaScript natif. Le stockage repose sur l'API `localStorage`. Le déploiement est prévu avec GitHub Pages.

## 6. Critères d'acceptation

- L'utilisateur peut ajouter une tâche non vide.
- L'utilisateur peut marquer une tâche comme terminée et annuler cette action.
- L'utilisateur peut supprimer une tâche.
- Les trois filtres affichent les bonnes tâches.
- Les tâches restent présentes après actualisation de la page.
- L'interface reste utilisable sur mobile.

## 7. Hors périmètre

Comptes utilisateurs, synchronisation cloud, partage de tâches, notifications et dates d'échéance.
