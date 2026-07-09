# maquette

Maquettes cliquables du nouveau site du **Club Alpin Français — Pays de Gex**, versionnées et datées.

**🔗 En ligne : https://caf-pdg.github.io/maquette/** (GitHub Pages)

> ⚠️ Contenu de **démonstration** (données fictives). Ce dépôt est public pour l'hébergement ; il n'est pas indexé (`robots.txt` + `noindex`).

## Structure

- `index.html` — page d'accueil (galerie) : liste toutes les versions, la plus récente en premier. **Générée automatiquement**, ne pas éditer à la main.
- `v1/`, `v2/`, … — une maquette autonome par version (jamais écrasée).
- `versions.json` — manifeste (numéro de version + timestamp ISO + note). Source de vérité de la galerie.
- `robots.txt` — bloque l'indexation par les moteurs de recherche.

## Publier une nouvelle version

Depuis le repo `website` (dossier frère) :

```bash
npm run publish:maquette -- "note décrivant la version"
# puis, ici :
git add -A && git commit -m "maquette vN" && git push
```

Le script copie la maquette source (`website/docs/design/mockup/`) dans un nouveau `vN/`, met à jour `versions.json` et régénère `index.html`.

Réparer la galerie après suppression manuelle d'une version : `node scripts/publish-maquette.mjs --reindex` (depuis `website`).

## Hébergement (GitHub Pages — à activer une fois)

Settings → Pages → Source : **Deploy from a branch** → `main` / `/ (root)`.
URL publique : `https://caf-pdg.github.io/maquette/`. Chaque version est accessible à `…/maquette/vN/`.
