# IWJ4-CICD

Projet Node.js minimal et workflows GitHub Actions réalisés dans le cadre du TP CI/CD.

## Structure

- `src/` : module utilitaire (`math.js`) et point d'entrée (`index.js`).
- `tests/` : tests unitaires natifs avec `node --test`.
- `.github/workflows/` :
  - `exercice-1.yml` : validation sur push (`npm ci`, `npm test`, résumé de job).
  - `exercice-2.yml` : build manuel et publication d'artefact (`dist/`).
  - `exercice-3.yml` : pipeline complet build, matrice de tests (`ubuntu-latest` / `windows-latest`, Node 20 & 22) et déploiement vers `staging` ou `production`.

## Commandes locales

```bash
npm install
npm test
npm run build
```
