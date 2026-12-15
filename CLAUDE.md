# Mermaid6

Éditeur open source (MIT) pour écrire, prévisualiser et exporter des diagrammes Mermaid. Tout se passe dans le navigateur : ni compte, ni backend, ni envoi de source à un serveur.

## Stack

- React 19, TypeScript 6, Vite 8, CodeMirror 6
- Mermaid 12.0.0 (version figée), DOMPurify, `yaml`
- Node 24 (`.node-version`), npm
- Tests : Playwright (Chromium), `node --test` pour les scripts de release
- Production : fichiers statiques servis par nginx non root (Docker)

## Commandes

| Commande                                  | Rôle                                              |
| ----------------------------------------- | ------------------------------------------------- |
| `npm ci`                                  | Installer les dépendances                         |
| `npm run dev`                             | Serveur de développement, http://127.0.0.1:5173   |
| `npm run check`                           | Formatage, lint, typage et build                  |
| `npm run lint` / `npm run format`         | Lint seul / formater le dépôt                     |
| `npm run build`                           | Typage et build dans `dist/`                      |
| `npm test`                                | Suite Playwright complète                         |
| `npx playwright test tests/<nom>.spec.ts` | Un seul fichier de tests                          |
| `npm run test:release`                    | Tests des scripts de release                      |
| `docker compose up --build --wait`        | Image de production locale, http://127.0.0.1:8080 |

- **`npm test` sert `dist/`, pas le code source** : lancer `npm run build` avant, sinon les tests portent sur l'ancien build.
- Chromium s'installe une fois avec `npx playwright install --with-deps chromium`.
- Le test du conteneur dans `smoke.spec.ts` est ignoré sans `PLAYWRIGHT_BASE_URL`. La CI lance toute la suite contre le conteneur avec `PLAYWRIGHT_BASE_URL=http://127.0.0.1:8080 npm test`.

Sur la VM kami, Node n'est pas installé. Passer par l'image Playwright, dont la version doit suivre celle de `@playwright/test` :

```sh
docker run --rm --init --ipc=host --network host -u "$(id -u):$(id -g)" \
  -e HOME=/tmp -v "$PWD:/app" -w /app \
  mcr.microsoft.com/playwright:v1.63.0-noble \
  bash -c "npm ci && npm run check && npm test"
```

## Architecture

- `src/main.tsx`, `src/Root.tsx` : montage et routage par chemin, sans bibliothèque. `/` → `App.tsx`, `/examples` → `CataloguePage.tsx`, `/editor` → `editor/EditorEntry.tsx`. Les deux dernières pages sont chargées à la demande.
- `src/editor/` : page d'édition, CodeMirror, complétions, rendu (`render.ts`), brouillon (`drafts.ts`), import et export SVG/PNG.
- `src/components/` : composants partagés et navigateur du catalogue.
- `src/catalogue.ts`, `src/models.ts` : exemples Mermaid intégrés et palettes.
- `src/preferences.tsx` : langue, thème et leur persistance.
- `src/i18n/` : traductions de l'interface et du catalogue.

À préserver :

- **Rendu** : toujours passer par `renderDiagram`. La configuration de Mermaid est globale, donc les rendus sont sérialisés et les résultats dépassés ignorés.
- **Sécurité** : `securityLevel: 'strict'`, liste `secure`, nettoyage DOMPurify et CSP de `index.html`. Aucune ressource externe.
- **Source de l'utilisateur** : jamais traduite ; les changements de style conservent les commentaires et réglages du YAML.
- **Données persistées** : brouillon IndexedDB (`mermaid6`, store `drafts`, clé `current`) et préférences localStorage (`mermaid6.preferences`). Rester compatible avec les données existantes.

## Conventions

- Prettier (guillemets simples, virgules finales) couvre aussi le Markdown. ESLint sans aucun avertissement.
- Versions npm exactes (`.npmrc`). Dans les workflows, actions tierces figées par SHA.
- Commits : préfixe conventionnel et description en français au présent, par exemple `fix: conserve le nom du brouillon`.
- Code, clés et noms de fichiers en anglais.
- Textes d'interface : la chaîne anglaise sert de clé ; ajouter FR, ES et DE dans la même PR et mettre à jour `docs/strings-complet.json`. Ne pas assembler de phrases par fragments. Voir `docs/strings.md`.
- Interface : vérifier mobile et bureau, thèmes clair et sombre, clavier, focus visible et noms accessibles.
- Nouvel exemple ou mise à jour de Mermaid : rejouer toute la suite et mettre à jour `docs/diagrammes.md`.
- Changement de comportement : ajouter ou adapter un test dans `tests/`.

## Release

Pousser un tag `v*` **publie** une GitHub Release et une image GHCR : ne le faire qu'avec l'accord explicite de kannushi.

1. Sur une branche : `npm version X.Y.Z --no-git-tag-version` (met à jour `package.json` et `package-lock.json`), puis PR.
2. Après le merge par kannushi et une CI verte sur `main` : `git tag -a vX.Y.Z -m "Mermaid6 X.Y.Z"` puis `git push origin vX.Y.Z`.
3. `release.yml` valide les versions, relance la CI, construit une image candidate, la teste par digest sur amd64 et arm64, puis publie la release et les tags Docker.

Une préversion (`vX.Y.Z-rc.1`) ne met pas à jour `latest`. Ne jamais déplacer un tag publié : créer une nouvelle version. Détails et reprise sur échec : `docs/releases.md`.

## Documentation

- `docs/CONTRIBUTING.md` : attentes pour les contributions et les PR
- `_bmad-output/planning-artifacts/` : cadrage initial (PRD, architecture, epics). Utile pour l'historique ; le code fait foi.
