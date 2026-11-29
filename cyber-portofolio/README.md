# Portfolio de Mohamed ABOGOURIN — V2

Portfolio en français avec React 19, Vite 7, Three.js et Tailwind CSS, hébergé sur Cloudflare Workers Static Assets.

**[Site public](https://mohamed-abogourin-portfolio.awalabgr.workers.dev/)** · [Prévisualisation séparée](https://mohamed-abogourin-portfolio-v2-preview.awalabgr.workers.dev/) · [PR #1](https://github.com/wilo-ford/Cybersecurity-Portfolio/pull/1)

Publication approuvée par Mohamed le 29 novembre 2026. Branche : `design/editorial-luxury-cyber-v2`. La PR reste ouverte ; aucune fusion dans `main`. GitHub Actions teste et produit les captures, sans déploiement automatique.

Voir [LIVRAISON-V2.md](LIVRAISON-V2.md) pour les captures, tests, choix visuels et limites ; [A-COMPLETER.md](A-COMPLETER.md) pour les contributions et preuves à fournir personnellement.

## Démarrer

Installer Node.js LTS et pnpm, puis depuis ce dossier :

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Sous Windows, `portfolio.ps1` fournit aussi les commandes install, dev, check, build, preview, login et deploy.

## Modifier le portfolio

| Fichier | Contenu |
| --- | --- |
| `src/content.js` | Présentation, compétences, projets, parcours et coordonnées |
| `src/V2Hero.jsx` | Accueil, signature et dix compétences |
| `src/v2-reference.css` | Composition, typographie et responsive |
| `src/v2-theme.css` | Palette bleu nuit / bleu glacé des sections |
| `src/CrystalWebGL.jsx` | Cristal, fragments, réseau et animation 3D |
| `src/App.jsx` | Sections, blog et adaptation automatique |
| `src/Contact.jsx`, `src/contact.css` | Coordonnées et préparation WhatsApp |
| `public/cv-mohamed-abogourin.pdf` | CV téléchargeable à remplacer en conservant ce nom |
| `public/fonts/` | Polices locales et licences |
| `design/REFERENCE.md` | Provenance du décor et référence visuelle |

Les contenus vérifiés et les quatre write-ups Bandit sont conservés. Les autres pratiques distinguent ce qui figure dans le CV des livrables publics disponibles. Aucun résultat, certification ou expérience n’est inventé. Renseigner les preuves et contributions réelles dans les champs prévus de `src/content.js`. Les liens manquants restent masqués.

## Tester

```sh
pnpm check
pnpm build
pnpm test:browser
pnpm test:contact
pnpm screenshots
```

Les tests navigateur nécessitent Playwright et Chromium. Voir la procédure et les variables `PLAYWRIGHT_MODULE`, `EDGE_EXECUTABLE` et `PORTFOLIO_URL` dans le guide de livraison et le workflow du dépôt. Ils n’envoient aucun message WhatsApp réel. Les anciens scripts V1 de globe/terminal sont conservés comme historiques ; la suite courante est `scripts/browser-v2.mjs`.

La compilation génère l’accueil et sept fiches projet en HTML, ainsi que le sitemap, robots.txt et la page 404. Ne pas modifier directement `dist/`.

## Prévisualiser et publier

```sh
pnpm exec wrangler login
pnpm exec wrangler whoami
pnpm check
pnpm deploy:preview
```

La prévisualisation cible un Worker séparé avec `noindex, nofollow`. Après accord explicite de Mohamed pour une nouvelle publication :

```sh
pnpm deploy
```

Cette commande reconstruit le site et met à jour le Worker principal via `wrangler.jsonc`, en conservant son adresse publique. Ne jamais versionner de clé API. Aucun abonnement n’a été modifié ; le projet utilise uniquement des assets statiques, sans service payant ajouté.

## Fonctionnement et limites

Le cristal s’ouvre au clic, Entrée ou Espace et révèle un réseau 3D ; le second clic referme ses huit fragments. Three.js est différé sur ordinateur, plafonné à 30 images/s et à un pixel ratio de 1,25. Les animations s’arrêtent hors écran ou dans un onglet masqué et respectent la préférence de mouvement réduit du système.

Sur mobile, avec économie de données ou sans WebGL, un cristal vectoriel interactif prend le relais. La qualité s’adapte automatiquement ; les anciens boutons de mode et de pause ont été retirés.

L’architecture et les reflets du sol sont un décor avec parallaxe limitée ; le cristal est une géométrie 3D réelle. La typographie combine Tinos et une signature Cormorant Garamond italique, avec volutes SVG. La police originale de la maquette n’est pas identifiée avec certitude. Les limites de comparaison et de validation matérielle sont détaillées dans le guide.

Le formulaire prépare un message WhatsApp à relire puis envoyer par le visiteur. Aucune donnée de formulaire n’est stockée sur le serveur. Le téléphone et WhatsApp conservent le numéro béninois fourni, avec le préfixe national 01.

## Livrables

- `screenshots/` : rendus desktop et mobile, cristal ouvert et pages projet.
- `audit/` : rapports et preuve de publication.
- `LIVRAISON-V2.md` : procédure détaillée de mise à jour et limites.
- `CONTENU.md`, `A-COMPLETER.md` : provenance des contenus et compléments personnels.
