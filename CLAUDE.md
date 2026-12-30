# CLAUDE.md — lallemand.casa

## Contexte du projet

Site portfolio personnel de Frédéric Lallemand, hébergé via GitHub Pages sur le domaine `lallemand.casa` (fichier CNAME présent).

**Etat actuel (2026-12-03) : site "Portfolio Cinéma" en ligne, dépôt nettoyé.** HTML/CSS/JS statique, vanilla.

- **Site en ligne** : `index.html` + `CSS/styleCasa.css` + `JS/appCasa.js` + `JS/donneesCasa.js`.
- **Démos du Web lab** : dans `demos/`.
- L'ancien site, les anciennes galeries et le prototype de design ont été supprimés (récupérables dans l'historique Git).

Reste à faire (voir `AVANCEMENT.md`) : Phase 5 (un point cosmétique mineur reporté, non bloquant), Phase 7 (intégration future de l'app **MotoShop** dans la section `#project`, à la place ou en complément de la démo Dashboard Statistics).

---

## REGLE ABSOLUE — le dépôt est LA référence pour les données

**`index.html`, `JS/donneesCasa.js` (photos et vidéos) et `media/` sont la référence officielle pour TOUTES les données du site : textes, liens, ID YouTube, noms de photos, formats.** Ne jamais inventer une donnée, ni faire confiance par défaut à un prototype de design généré par IA pour du contenu factuel.

---

## Règles de travail pour Claude Code

1. **Toujours lire le fichier d'étape concerné** avant de générer du code
2. **Ne jamais écraser** un fichier existant sans demander confirmation
3. **Une étape à la fois** — ne pas sauter d'étape
4. **Variables secrètes** dans `.env` — jamais en dur dans le code
5. **Tout en français** — commentaires, noms de variables, noms de fonctions, clés de contexte. Exception uniquement pour les noms imposés par Django/Python/librairies externes (urlpatterns, cleaned_data, is_staff, commit, verbose_name, wrapper, form, etc.)

---

## Structure actuelle du projet

```
LallemandFrederic_New/
├── index.html                    ← site EN LIGNE (Portfolio Cinéma, statique)
├── CNAME                         ← domaine lallemand.casa
├── logo_LF.png                   ← logo officiel
├── CLAUDE.md                     ← ce fichier
├── AVANCEMENT.md                 ← suivi étape par étape (historique)
├── CSS/styleCasa.css             ← CSS du site
├── JS/
│   ├── appCasa.js                ← JS du site : thème, parallax, reveal, filtres, curseur, cartes
│   └── donneesCasa.js            ← données de la galerie photo et des films
├── media/                        ← SOURCE OFFICIELLE DES IMAGES
│   ├── parallax/                 ← couches du parallax (PNG/) + images de la démo parallax
│   ├── images/                   ← photos Liège
│   ├── panoramiques/Galerie_Pano/
│   ├── mini_planetes/
│   ├── imgEffet/                 ← textures des démos
│   └── imgCursor/                ← curseur d'une démo
└── demos/                        ← démos du Web lab
    ├── *.html                    ← CardAnim, CardAnim02, Cardanim03, Navbar1, Navbar3, PluiesDeMots, parallax01, pageLogin
    ├── CSS/
    └── JS/
```

---

Compromis : Ces recommandations privilégient la prudence à la rapidité. Pour les tâches simples, faites preuve de discernement.

1. Réfléchissez avant de coder
   Ne présumez de rien. N'ignorez pas votre confusion. Mettez en lumière les compromis.

Avant la mise en œuvre :

Énoncez clairement vos hypothèses. En cas de doute, posez des questions.
S'il existe plusieurs interprétations, présentez-les – ne choisissez pas en silence.
S'il existe une solution plus simple, dites-le. N'hésitez pas à faire valoir vos objections lorsque cela est justifié.
Si quelque chose n'est pas clair, arrêtez-vous. Nommez ce qui vous paraît confus. Posez des questions. 2. La simplicité d'abord
Code minimal permettant de résoudre le problème. Rien de spéculatif.

Aucune fonctionnalité supplémentaire n'est requise.
Pas d'abstractions pour le code à usage unique.
Aucune « flexibilité » ni « configurabilité » qui n'ait été demandée.
Aucune gestion des erreurs pour les scénarios impossibles.
Si vous écrivez 200 lignes alors qu'il n'y en aurait que 50, réécrivez-les.
Demandez-vous : « Un ingénieur senior dirait-il que c'est trop compliqué ? » Si oui, simplifiez.

3. Modifications chirurgicales
   Ne touchez qu'à ce que vous devez. Ne nettoyez que vos propres dégâts.

Lors de la modification de code existant :

Ne modifiez pas le code, les commentaires ou la mise en forme adjacents.
Ne remaniez pas ce qui n'est pas cassé.
Respectez le style existant, même si vous le feriez différemment.
Si vous remarquez du code mort sans rapport avec le sujet, signalez-le – ne le supprimez pas.
Lorsque vos modifications créent des éléments orphelins :

Supprimez les importations/variables/fonctions que VOS modifications ont rendues inutilisées.
Ne supprimez pas le code mort préexistant sauf si cela vous est demandé.
Le test : chaque ligne modifiée doit correspondre directement à la requête de l’utilisateur.

4. Exécution axée sur les objectifs
   Définir les critères de réussite. Boucler jusqu'à vérification.

Transformer les tâches en objectifs vérifiables :

"Ajouter une validation" → "Écrire des tests pour les entrées invalides, puis les faire réussir"
« Corriger le bug » → « Écrire un test qui le reproduit, puis s'assurer qu'il réussisse »
« Refactoriser X » → « S'assurer que les tests réussissent avant et après »
Pour les tâches en plusieurs étapes, veuillez décrire brièvement le plan :

1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
   Des critères de réussite rigoureux permettent une autonomie totale. Des critères faibles (« faire en sorte que ça marche ») nécessitent des clarifications constantes.

Ces directives fonctionnent si : moins de modifications inutiles dans les différences, moins de réécritures dues à une complexité excessive, et les questions de clarification sont posées avant la mise en œuvre plutôt qu'après les erreurs.

---

## Le design "Portfolio Cinéma" — maintenant en ligne

Design fait avec Claude Design (prototype React), **converti en HTML/CSS/JS statique le 2026-07-02**.

### Design system (`CSS/styleCasa.css`)

| Variable             | Valeur dark | Valeur light |
| -------------------- | ----------- | ------------ |
| `--bg`               | `#15110d`   | `#ece4d2`    |
| `--bg-raise`         | `#1e1711`   | `#e3dac6`    |
| `--bg-3`             | `#271e15`   | `#d8ceb6`    |
| `--ink`              | `#fffae1`   | `#1c1710`    |
| `--ink-dim`          | `#b0a488`   | `#6a5f4c`    |
| `--amber`            | `#cf9548`   | `#a4661f`    |
| `--slate`            | `#7fa0a8`   | `#3f6067`    |
| `--red` (REC/tampon) | `#c9503f`   | `#b23f30`    |

Thème par défaut : dark (`data-theme="dark"` sur `<body>`).

### Polices

- `Instrument Serif` (italic) — titres hero et sections
- `Work Sans` (300/400/500/600) — corps de texte
- `JetBrains Mono` (400/500/600) — labels, codes, numéros, brand
- `Dancing Script` (400 à 700) — accent signature

Règle (2026-07-03) : sur desktop, le texte "à lire" (paragraphes, descriptions, valeurs de contact, champ de formulaire, menu de nav top) ne descend jamais sous 16px — plancher fixé suite à un retour utilisateur. Le mobile garde ses tailles d'origine (souvent plus petites), et les micro-labels typographiques volontairement discrets (numéros `L01`, tags "HTML · CSS...", timecodes, catégories en petites capitales JetBrains Mono) restent en dessous, non concernés par cette règle.

### Sections (`index.html`)

| ID          | Numéro                   | Titre                        |
| ----------- | ------------------------ | ---------------------------- |
| `#top-card` | —                        | Carte de titre / hero        |
| `#about`    | 01 — À propos            | Deux métiers, un seul regard |
| `#gallery`  | 02 — Photographie        | Liège, en pleine lumière     |
| `#films`    | 03 — Films               | Moyens & courts métrages     |
| `#credits`  | 04 — Générique technique | Ce que je sais faire         |
| `#project`  | 05 — Web lab             | Ce que je construis.         |
| `#contact`  | —                        | Contact                      |

Note : la section `#project` (2026-07-03) est maintenant une mécanique interactive — une fenêtre `.project-card` affiche le projet actif (tags, titre, description, bouton démo ou "Bientôt disponible"), et huit cartes `.lab-item` (`L01`-`L08`) en dessous permettent de changer ce projet au survol (desktop) ou au clic (partout) — voir `JS/appCasa.js`. Par défaut la fenêtre affiche Dashboard Statistics (`L02`, lien réel vers `https://lallemand-fred.github.io/Statistics-Dashboard/`). `MotoShop` (`L07`) et `Réservation Tennis` (`L08`, projet Python — résa de terrain + gestion admin) sont déjà dans la liste en "Bientôt disponible" ; MotoShop prendra la place de Dashboard par défaut une fois déployé (Phase 7, cf. `AVANCEMENT.md`).

### Comportements implémentés (déjà en place dans `index.html`/`JS/appCasa.js`)

Specs validées avec Claude Design et actuellement en place dans le site statique :

- Parallax : 5 couches, multiplicateurs de scroll exacts `0.40/0.35/0.30/0.17/0.08`, titres Dancing Script. Pas de HUD ("REC", "SCÈNE 01") entre le parallax et la section suivante.
- About : colonne gauche sticky, timeline qui apparaît au scroll.
- Galerie : pellicule horizontale, filtres, flèches, images en pleine couleur.
- Films : même principe que la galerie, filtres par catégorie, vignettes YouTube.
- Sprocket : 30 perforations, utilisé 6 fois.
- Reveal on scroll : IntersectionObserver (threshold 0.12), respecte `prefers-reduced-motion`.
- Curseur glow ambre, actif seulement au survol des éléments importants, désactivé sur tactile.
- Thème clair/sombre togglable, navbar avec flou + bordure au scroll, grain de film en overlay.
- Design haute fidélité : reproduction pixel-près attendue si on retouche le CSS, pas de réinterprétation libre.
- Web lab (`#project`) : fenêtre projet + cartes interactives `L01`-`L08`, voir note dans le tableau des sections ci-dessus.

---

## Plan de migration — grandes phases

Voir `AVANCEMENT.md` pour le détail étape par étape et l'historique complet des corrections.

---

## Notes techniques importantes

- Formulaire de contact : Web3Forms (`https://api.web3forms.com/submit`) dans `index.html`
- La section "Liens travaux WEB" reste supprimée dans le nouveau design (pas pertinente dans un portfolio pro)
- Garder le CNAME intact
- Ajouter ou modifier une photo ou une vidéo : dans `JS/donneesCasa.js`
