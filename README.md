# Personal Recipe Organizer

A responsive interface prototype for a personal recipe collection. This project is being developed for MTM6302.

## Project status

**Milestone 3:** HTML and CSS interface prototype prepared; JavaScript behaviour is documented as pseudocode in `js/script.js` and is not yet fully implemented.

The recipe cards visible in the prototype are representative sample content, not preloaded saved user data. The planned final application starts with an empty collection and stores recipes in the browser's Local Storage.

## Run locally

1. Open this project folder in your code editor.
2. Start a local development server (for example, the Live Server extension in VS Code).
3. Open the local server URL in a browser.
4. Inspect the page at wide and narrow viewport sizes.

The page entry point is `index.html`.

## Project structure

```text
.
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
├── docs/
│   ├── milestone-3-progress.md
│   └── wireframes/
└── README.md
```

## Documentation

- [Milestone 3 progress note](docs/milestone-3-progress.md)
- [Milestone 2 wireframes](docs/wireframes/README.md)

## Planned application behaviour

The final JavaScript implementation will support adding, browsing, editing, deleting, searching, filtering, and clearing recipes. Recipe data will be stored locally in the browser using the key `personalRecipeOrganizerRecipes`. No external API is required.

## GitHub Pages

After uploading these files to the root of the existing repository, configure GitHub Pages to publish from the `main` branch and `/ (root)` folder (or the branch/folder already selected for your repository).

Published site: add/confirm the working GitHub Pages URL here after deployment verification.

Repository: https://github.com/gekosoup/mtm6302-final-tylo-0002
