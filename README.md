# Kasa

Application de location de logements entre particuliers, réalisée en React dans le cadre de la formation Développeur Intégrateur Web d'OpenClassrooms.

**[Voir le site en ligne](https://wesley971.github.io/Kasa/)**

![Page d'accueil de Kasa : bannière et grille de logements](docs/screenshots/home.jpg)

## Ce que j'ai fait

- Découpage de la maquette Figma en composants React réutilisables : carrousel, menu déroulant (collapse), notation en étoiles, tags, cartes de logement.
- Navigation entre les pages avec React Router : accueil, à propos, fiche logement et page 404 pour un logement introuvable.
- Données des logements lues depuis un fichier JSON, en attendant une vraie API.
- Mise en page en SASS, organisée par composant, et responsive du mobile au desktop.

| Fiche logement | À propos (mobile) |
| --- | --- |
| ![Fiche d'un logement avec carrousel photo, hôte et notation](docs/screenshots/logement.jpg) | ![Page À propos sur mobile avec les menus déroulants](docs/screenshots/mobile.jpg) |

## Stack

React 18, React Router 6, SASS, Vite.

## Lancer le projet

```bash
npm install
npm run dev
```
