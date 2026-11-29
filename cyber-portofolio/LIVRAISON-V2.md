# Livraison V2 — Mohamed ABOGOURIN

Branche : `design/editorial-luxury-cyber-v2` · [PR #1](https://github.com/wilo-ford/Cybersecurity-Portfolio/pull/1).

Cette version a été publiée en production le 29 novembre 2026 après l’accord explicite de Mohamed. La PR reste ouverte : aucune fusion dans `main` n’a été effectuée. GitHub Actions compile, teste et conserve les captures ainsi que le build ; aucun workflow ne déploie automatiquement. La configuration de production `wrangler.jsonc` est conservée. La prévisualisation utilise un Worker distinct, sans binding ni accès à des données de production.

## Examiner la version

- Site principal : <https://mohamed-abogourin-portfolio.awalabgr.workers.dev/>
- Prévisualisation séparée : <https://mohamed-abogourin-portfolio-v2-preview.awalabgr.workers.dev/>
- [Accueil 1536 × 864](screenshots/accueil-1536x864.png)
- [Accueil 1440 × 900](screenshots/accueil-1440x900.png)
- [Accueil mobile 390 × 844](screenshots/accueil-390x844.png)
- [Cristal ouvert](screenshots/cristal-ouvert-1536x864.png)
- [Page desktop complète](screenshots/page-1536.png) et [page mobile complète](screenshots/page-390.png)
- Palette des projets harmonisée : [desktop](screenshots/projets-1440x900.png), [mobile](screenshots/projets-390x844.png) et [fiche projet](screenshots/projet-detail-1440x900.png).

La prévisualisation est publique et porte l’en-tête `X-Robots-Tag: noindex, nofollow`, ainsi qu’un `robots.txt` interdisant l’indexation. Ce n’est pas un contrôle d’accès.

## Réalisation

L’interface reprend la composition de la référence finale : arches de pierre éclairées, ciel bleu et rose, montagnes, sol sombre, nom en serif italique ivoire et bleu glacé, cartes vitrées, monogramme et grille de dix compétences. L’interface est véritablement responsive ; le décor ne contient ni texte, ni carte, ni cristal. Sa provenance et son prompt sont dans [design/REFERENCE.md](design/REFERENCE.md).

La palette V2 s’applique également aux schémas, terminaux, voyants, aperçus et fiches de tous les projets : bleu nuit, bleu glacé et bleu lumineux. Les anciens accents verts ont été retirés. Le bloc de documentation et le contact WhatsApp emploient aussi cette palette. Les couleurs communes sont regroupées dans `src/v2-theme.css`.

Le cristal Three.js comporte huit fragments de verre en prismes triangulaires, avec reflets d’environnement, biseaux lumineux, circuits fins attachés aux faces, particules et anneau orbital diagonal indépendant. Le socle comporte trois niveaux métalliques et un dessus bleu nuit. Au clic, Entrée ou Espace, les fragments s’écartent et tournent autour d’un réseau volumétrique à treize nœuds. Le message « Explorez mon univers cybersécurité » apparaît et les cartes Pentest, SOC et Sécurité SI s’illuminent comme entrées vers les compétences et projets. Le second clic referme la géométrie. La transition dure 1,1 seconde indépendamment du nombre d’images affichées. Le bouton expose son état et un statut textuel est annoncé.

La typographie combine Tinos pour les textes et le prénom, et Cormorant Garamond gras italique pour ABOGOURIN, avec des courbes SVG autour du A et sous le nom. Les lettres du nom conservent leurs proportions naturelles, sans étirement horizontal. La famille exacte de l’image n’est pas identifiée avec certitude. La présentation indique « Étudiant à l’ESGIS, la pratique comme fil conducteur ». Les autres contenus vérifiés sont conservés.

Les cartes animent des nœuds, un signal et des couches protectrices. Les cartes et boutons répondent au survol et au focus. Le monogramme a un halo lent ; les compétences, projets, notes et éléments de parcours apparaissent au scroll. La navigation suit la section active. La parallaxe du décor est limitée à quelques pixels.

Les sept sections, sept fiches projet partageables, CV, coordonnées et quatre write-ups Bandit sont conservés. Le formulaire prépare un message WhatsApp à relire avant envoi ; aucun serveur ne collecte les messages. Les liens absents restent absents. Git remplace Burp Suite dans le bandeau car seuls les éléments documentés sont affichés. Les orientations Pentest/SOC/SI ne prétendent pas constituer une expérience professionnelle.

## Performance et accessibilité

- Three.js est un chunk différé : démarrage après le contenu sur ordinateur, aucun téléchargement WebGL par défaut sur mobile ou connexion avec économie de données.
- Rendu plafonné à 30 images/s et pixel ratio 1,25 ; aucune ombre temps réel ni post-traitement lourd. Les animations WebGL s’arrêtent hors écran, dans un onglet caché et en pause. Le dernier rendu est conservé lors de la pause.
- Adaptation automatique à la largeur, au pointeur et à l’économie de données ; repli vectoriel interactif si WebGL échoue. Les boutons de mode et de pause ont été retirés à la demande de Mohamed, ainsi que les anciennes préférences mémorisées. Animations suspendues hors écran.
- Préférence de mouvement réduit du système prise en compte, focus visibles, lien d’évitement, menu clavier et modale avec restitution du focus.
- HTML pré-rendu : accueil et sept fiches consultables sans JavaScript. Les interactions 3D et le formulaire nécessitent JavaScript.
- Quatre styles Tinos locaux WOFF2 (~86 Ko) et la signature Cormorant Garamond (~39 Ko) ; décor WebP ~107 Ko. Aucun CDN à l’exécution.

## Vérifications et reproduction

Les dépendances du lockfile sont conservées. Environnement de validation : Windows, Node 24, Vite 7, Edge Chromium en mode headless. GitHub Actions utilise Node 22 et Chromium sous Linux.

```sh
pnpm install --frozen-lockfile
pnpm check
pnpm build
pnpm preview --host 127.0.0.1 --port 4173
```

Dans un second terminal, avec Playwright installé et un navigateur Chromium disponible :

```sh
pnpm test:browser
pnpm test:contact
pnpm screenshots
```

Le runner accepte `PLAYWRIGHT_MODULE` (chemin du module Playwright), `EDGE_EXECUTABLE` (facultatif) et `PORTFOLIO_URL` (facultatif). Le workflow montre une installation reproductible dans `/tmp/v2-playwright`. Pour un usage local standard : `npm install --prefix /tmp/v2-playwright playwright@1.58.2` puis installer Chromium avec Playwright. Sous Windows, utiliser un dossier temporaire équivalent et renseigner les variables.

Contrôles réalisés :

- Trois tests de contenu ; compilation Vite et pré-rendu des huit pages.
- Chromium aux dimensions 1536 × 864, 1440 × 900 et 390 × 844 ; absence de débordement également vérifiée à 320, 768, 1024 et 1280 pixels.
- Ouverture/fermeture au clavier ; animation géométrique complète ; pixels du canvas conservés après une ouverture en pause ; arrêt du rendu en pause et hors écran ; trois démontages/remontages du moteur.
- Échec WebGL simulé ; absence de chargement de Three.js sur mobile par défaut ; contenu sans JavaScript.
- Modale projet, focus initial et restitution, sept routes projet, téléchargement du PDF ; coordonnées, validation et encodage du formulaire. Aucune demande WhatsApp réelle n’est envoyée par les tests.
- `wrangler deploy --dry-run --config wrangler.preview.jsonc` : paquet de prévisualisation reconnu sans binding.

Les rapports JSON locaux sont dans `test-results/` ; GitHub Actions les joint à l’artefact des captures. Les anciens scripts `browser-check.cjs`, `motion-check.cjs` et `improvements-check.cjs` restent des références V1, avec des sélecteurs de globe/terminal ; la suite V2 exécutée par la CI est `browser-v2.mjs`.

Le contrôle d’intégrité distant vérifie le hash et les en-têtes de tous les fichiers publiés. Les mesures mobiles simulées historiques (CPU ×4, débit 1,6 Mbit/s, latence ajoutée 150 ms, cache navigateur désactivé) sont conservées dans `audit/v2-performance-after.json`. Elles concernaient la première version typographique Cormorant et ne décrivent pas les nouveaux fichiers Tinos. Aucun résultat LCP de cette ancienne version n’est présenté comme une mesure de la version actuelle. Le cristal et les polices doivent aussi être essayés sur les appareils physiques ciblés avant toute promesse de fluidité matérielle.

Vite signale un chunk Three.js supérieur à 500 Ko non compressé (~136 Ko gzip). Il est différé et absent du téléchargement mobile par défaut. Il ne s’agit pas d’un échec de compilation.

## Mettre à jour et prévisualiser

- Informations, niveaux, projets, parcours et liens : `src/content.js`.
- Intro, bandeau et dix tuiles : `src/V2Hero.jsx`.
- Décor, composition, responsive : `src/v2-reference.css`.
- Palette des sections et schémas : `src/v2-theme.css` ; polices locales dans `public/fonts/`.
- Géométrie, matériaux, animation et budgets WebGL : `src/CrystalWebGL.jsx`.
- CV : remplacer `public/cv-mohamed-abogourin.pdf` en gardant le nom du fichier.
- Notes du blog : liste dans `src/App.jsx`, liée aux quatre documents réels du dépôt.
- Image de partage : démarrer la prévisualisation locale, puis exécuter `node scripts/social-card.cjs` et reconstruire.

Après validation locale, publication de la **prévisualisation uniquement**, avec Wrangler authentifié :

```sh
pnpm deploy:preview
```

Ce script reconstruit `dist/`, copie le résultat dans un `dist-preview/` propre, ajoute la non-indexation puis cible le Worker V2 séparé. Le déploiement de livraison peut aussi employer le connecteur Cloudflare via les API officielles d’upload de Static Assets ; aucun secret n’est versionné. Voir la [documentation Cloudflare](https://developers.cloudflare.com/workers/static-assets/direct-upload/).

Ne lancer aucune publication de production et ne fusionner aucune PR sans l’approbation explicite de Mohamed.

Après un nouvel accord de publication et avec Wrangler authentifié sur le compte du projet, `pnpm deploy` reconstruit le site puis publie la production via `wrangler.jsonc`. Le build de production conserve l’indexation ; seul le Worker de prévisualisation reçoit `noindex, nofollow`.

## Écarts et limites connus

Le rendu suit la maquette, sans être une copie pixel à pixel. La géométrie temps réel et ses reflets sont simplifiés par rapport au cristal illustré. L’architecture est une image avec parallaxe et éclairage atmosphérique ; les reflets du sol ne sont pas des réflexions ray-tracées de la scène 3D. Les icônes et certains détails calligraphiques sont recréés en vectoriel/CSS. Sur mobile, la disposition devient verticale et le moteur CSS est utilisé par défaut.

Un contrôle ponctuel de Chromium headless, dont ANGLE identifie une Intel HD Graphics 5500, mesure environ 30 images/s sur trois secondes après correction de la cadence (contre environ 22 auparavant). Le rapport `audit/v2-crystal-runtime.json` précise le navigateur, la durée et les limites de cet échantillon. La pause via la préférence du système et l’ouverture réversible ont aussi été vérifiées. La RAM n’a pas été mesurée. Cela ne remplace pas un essai interactif sur les appareils ciblés, et aucun essai sur iPhone physique, score Lighthouse ou audit WCAG exhaustif n’est revendiqué.

Les contributions individuelles et livrables techniques manquants restent décrits dans [A-COMPLETER.md](A-COMPLETER.md). Aucun projet, résultat, certification ou expérience n’a été inventé.
