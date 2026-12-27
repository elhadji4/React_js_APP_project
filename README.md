# Gestionnaire de Tâches (To-Do List)

## Description

Application web de gestion de tâches réalisée avec React (Create React App) : elle permet d'ajouter, modifier, supprimer et marquer des tâches comme terminées, avec un filtre par statut.

Le code de l'application se trouve dans le sous-dossier `todo-list/`.

## Fonctionnalités

- Ajouter une tâche (titre et description, via le composant `AddTask`)
- Modifier une tâche existante (`EditTask`, édition en place depuis la liste)
- Supprimer une tâche
- Marquer une tâche comme complète / incomplète
- Filtrer les tâches par statut : toutes, terminées, non terminées (`TaskList` — filtre déjà implémenté)

Les tâches sont conservées uniquement en mémoire (état React, `useState`) : elles disparaissent au rechargement de la page, il n'y a pas de back-end ni de base de données.

## Installation

Prérequis : [Node.js](https://nodejs.org/) et npm.

```bash
git clone https://github.com/elhadji4/React_js_APP_project.git
cd React_js_APP_project/todo-list
npm install
```

## Utilisation

```bash
npm start
```

Ouvrez [http://localhost:3000](http://localhost:3000) dans votre navigateur.

Autres scripts disponibles dans `todo-list/` : `npm run build` (build de production), `npm test` (tests Jest / React Testing Library, un test par défaut dans `src/App.test.js`).

## Technologies

- React 18 (`react`, `react-dom`)
- Create React App (`react-scripts` 5)
- JavaScript, HTML, CSS (pas de framework CSS)
- Tests : Jest, React Testing Library

## Structure

- `todo-list/src/App.js` : composant racine, détient l'état des tâches et les opérations (ajout, mise à jour, suppression, bascule terminé)
- `todo-list/src/components/` : `AddTask.js`, `TaskList.js`, `Task.js`, `EditTask.js`
- `todo-list/README.md` : documentation par défaut de Create React App (en anglais)
