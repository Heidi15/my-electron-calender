# Little Calendar

Une petite app de bureau faite avec [Electron](https://www.electronjs.org/). Elle affiche la date du jour et l'heure sur un fond d'écran pastel.

- Le jour et le mois en cours (`14` / `december`)
- Une horloge avec les heures, les minutes et les secondes, mise à jour chaque seconde
- Un fond d'écran illustré, avec le calendrier posé à droite
- Une fenêtre sans bordure, que l'on déplace en la faisant glisser

## Installation

Il faut [Node.js](https://nodejs.org/) installé sur l'ordinateur.

```bash
git clone <url-du-depot>
cd electron-app
npm install
```

## Lancer l'app

```bash
npm start
```

La fenêtre n'a pas de bordure, donc pas de bouton pour la fermer : clique dessus puis fais **Cmd+Q** (ou **Alt+F4** sous Windows).

Pendant que tu modifies `index.html`, `styles.css` ou `script.js`, recharge la fenêtre avec **Cmd+R** au lieu de relancer l'app. Si tu modifies `main.js`, relance l'app.

## Structure

| Fichier | Rôle |
| --- | --- |
| `main.js` | Crée la fenêtre Electron (taille 1466×822, sans bordure) |
| `index.html` | Le contenu : titre, jour, mois, horloge |
| `styles.css` | Le style : fond d'écran, cadres, position du calendrier |
| `script.js` | Remplit la date et l'heure, et les met à jour chaque seconde |
| `assets/` | Les images : fond d'écran et cadres du calendrier |

## Police

Le design utilise la police **Pixeboy**. Elle n'est pas incluse dans le dépôt : sans elle, le texte s'affiche dans une police par défaut. Pour l'avoir, installe-la sur ton ordinateur, ou ajoute son fichier dans `assets/` avec un `@font-face` dans `styles.css`.
