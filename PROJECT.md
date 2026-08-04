# Projet — Refonte Portfolio David Ducarme

## Contexte général

**Client :** David Ducarme (Dave)  
**Profil :** Étudiant en Bachelor Communication & Webmarketing — MyDigitalSchool Angers (2024–2025)  
**Objectif final :** Remplacer le site WordPress existant par un portfolio moderne en HTML/CSS/JS pur  
**Recherche active :** Alternance MBA Expert Marketing Digital (rentrée 2025)  
**Site original :** https://david-ducarme.mds-angers.yt/page-daccueil/

---

## Objectifs du projet

1. Créer un portfolio qui **positionne David comme un junior expert**, pas comme un simple étudiant
2. Mettre en valeur les 7 projets de manière structurée et professionnelle
3. Refléter ses compétences digitales à travers le portfolio lui-même
4. Être prêt à l'intégration des vrais visuels (photos, mockups, captures)

---

## Stack technique

| Élément | Choix |
|---|---|
| Langage | HTML5 / CSS3 / JavaScript (vanilla) |
| Framework | Aucun — code pur |
| Fonts | Google Fonts CDN |
| Déploiement | À définir (Vercel possible) |
| Build tool | Aucun |

---

## Design System

### Palette de couleurs (décidée par David — capture fournie)

| Token | Hex | Usage |
|---|---|---|
| `--bg` | `#FFFFFF` | Fond principal |
| `--surface` | `#F6F5F4` | Fond cartes / sections |
| `--surface-2` | `#D7D7D7` | Placeholders, surfaces marquées |
| `--text` | `#262626` | Texte principal |
| `--text-muted` | `#8A8A8A` | Texte secondaire |
| `--accent` | `#8C2425` | Rouge bordeaux — accent principal |
| `--accent-deep` | `#260A0A` | Bordeaux noir — titres hero |
| `--accent-dim` | `rgba(140,36,37,0.07)` | Fonds teintés |
| `--border` | `#E3E3E3` | Bordures et séparateurs |

### Typographie

| Rôle | Police | Poids | Source |
|---|---|---|---|
| Titres / Display | **Sen** | 700, 800 | Google Fonts |
| Corps / UI | **DM Sans** | 400, 500, 600 | Google Fonts |

### Animations

- Scroll reveal : `[data-reveal]` → IntersectionObserver → classe `is-visible`
- Délais échelonnés : `data-reveal-delay="1|2|3|4"`
- Nav : transparente → blur blanc au scroll (`is-scrolled`)
- Scan line animée dans le hero (accent bordeaux)
- Hover cartes : `translateY(-5px)` + ombre

---

## Architecture des fichiers

```
Dave/
├── PROJECT.md                     ← Ce fichier
├── index.html                     ← Page d'accueil
├── bio.html                       ← Parcours / compétences / expériences
├── projets.html                   ← Grille filtrée de tous les projets
├── contact.html                   ← Formulaire + infos + badge disponibilité
├── mentions-legales.html          ← À créer
├── confidentialite.html           ← À créer
├── css/
│   └── global.css                 ← Design system complet (tokens + tous les composants)
├── js/
│   └── main.js                    ← Nav, scroll reveal, filtre projets, formulaire
├── assets/
│   ├── cv-david-ducarme.pdf       ← À intégrer
│   └── images/                    ← À intégrer (photos, mockups)
└── projets/
    ├── helie-solution.html        ← Case study complet (5 sections)
    ├── sparklecom.html
    ├── mydigitalproject.html
    ├── movex.html
    ├── ecuatrip.html
    ├── vintage-eleven.html
    └── diverses-creations.html
```

---

## Pages & contenu

### index.html — Accueil
- **Hero :** "Hello, je suis David." — grand titre Sen 800 couleur `#260A0A`
- **Eyebrow :** "Communication & Webmarketing" en rouge bordeaux
- **Sub :** statut + recherche d'alternance
- **CTAs :** Télécharger CV (primaire) + LinkedIn (ghost)
- **Section :** 3 projets sélectionnés (Hélie, MoveX, Vintage Eleven)
- **Teaser bio :** Citation + 3 stats (7 projets / 2 stages / 5+ outils)
  - Fond `#260A0A` (sombre) pour contraster avec le reste du site light

### bio.html — À propos
- **Header :** "Mon parcours en quelques clics"
- **Intro :** Photo placeholder + texte biographique complet (XPS)
- **Citation :** Richard Branson — "Les opportunités d'affaires sont comme les bus…"
- **Compétences :** 4 catégories en grille (Stratégie / Webdesign / Analytics / Outils+Langues)
- **Formation :** Timeline (MBA 25-27 / Bachelor 24-25 / Bachelor 22-23 / BTS 19-21)
- **Expériences :** Timeline (Hélie / SparkleCom / SA Even / Acero Ecuatoriano / Evolis)

### projets.html — Portfolio
- **Filtre :** Tous / Professionnel / Scolaire / Personnel
- **Grille :** 3 colonnes → 2 → 1 (responsive)
- **7 projets :** avec tags colorés (rouge pro / bleu école / vert perso)

### contact.html — Contact
- **Formulaire :** Nom, Email, Sujet, Message
- **Infos :** Email, LinkedIn, Localisation (Angers 49), CV PDF
- **Badge :** "Disponible" pulsant — alternance MBA septembre 2025

---

## Les 7 projets

| # | Nom | Catégorie | Période | Slug |
|---|---|---|---|---|
| 1 | Hélie Solution | Pro | Mars–Juin 2025 | `helie-solution.html` |
| 2 | SparkleCom | Pro | Nov–Déc 2024 | `sparklecom.html` |
| 3 | MDP — Bridge Plus | Scolaire | 2024–2025 | `mydigitalproject.html` |
| 4 | MoveX | Scolaire | 2024 | `movex.html` |
| 5 | Ecuatrip | Scolaire | 2024 | `ecuatrip.html` |
| 6 | Vintage Eleven | Scolaire | 2024 | `vintage-eleven.html` |
| 7 | Diverses Créations | Personnel | 2024 | `diverses-creations.html` |

### Détail case study Hélie Solution (le plus complet)
5 sections avec copy issu du XPS :
1. Introduction + équipe (Julien / Maxime / David)
2. Supports digitaux & print (brochure InDesign + cartes de visite)
3. Réseaux sociaux & analytics (stratégie, +83 abonnés LinkedIn, KPIs)
4. Audit & optimisation SEO (Odoo Analytics, Google My Business)
5. Refonte site web + Stratégie marketing globale
- Lien dossier Calameo : https://www.calameo.com/books/007971851d90c0a40f61b
- Lien articles : https://web.heliesolution.fr/articles

---

## Profil David — Données clés

**Formation :**
- MBA Expert Marketing Digital — MyDigitalSchool (2025–2027, en cours / recherche alternance)
- Bachelor Communication & Webmarketing — MyDigitalSchool (2024–2025)
- Bachelor Commerce & Marketing — Campus Sacré Cœur La Salle (2022–2023)
- BTS Commerce International — Campus Saint Gabriel (2019–2021)

**Outils maîtrisés :**
Adobe Suite (Photoshop, InDesign, Illustrator, Premiere Pro) · Figma · Canva · WordPress · Elementor · Odoo · Meta Business Suite · HubSpot CRM · Google My Business

**Langues :**
- Français (natif)
- Espagnol (bilingue — origines équatoriennes)
- Anglais (notions)

**Compétences clés :**
Community management · Stratégie Social Media · Marketing digital · UI Design · Maquettage Figma · SEO · Création de contenus visuels & vidéo

---

## Avancement

### Séance 1 — 2026-08-03

#### Analyse du site existant
- [x] Fetch et analyse complète du site WordPress actuel
- [x] Extraction du copy depuis le fichier XPS (`Copywriting Site David Ducarme.xps`)
- [x] Diagnostic : thème générique, typos incohérentes, page Bio en 404, contact minimal, 0 animation

#### Plan d'action établi
- [x] Choix stack : HTML/CSS/JS pur (pas de framework)
- [x] Architecture 4 pages + 7 case studies définie
- [x] Workflow : squelette + copy → puis remplacement des placeholders images

#### Design system
- [x] **V1 initial :** dark mode, Syne + Inter, accent orange `#FF5533`
- [x] **V2 (demande David) :** light mode, **Sen + DM Sans**, palette bordeaux issue de la capture
  - `#260A0A` / `#8C2425` / `#262626` / `#D7D7D7`

#### Fichiers créés (ossature complète)
- [x] `css/global.css` — design system complet
- [x] `js/main.js` — nav, scroll reveal, filtre, formulaire
- [x] `index.html`
- [x] `bio.html`
- [x] `projets.html`
- [x] `contact.html`
- [x] `projets/helie-solution.html`
- [x] `projets/sparklecom.html`
- [x] `projets/mydigitalproject.html`
- [x] `projets/movex.html`
- [x] `projets/ecuatrip.html`
- [x] `projets/vintage-eleven.html`
- [x] `projets/diverses-creations.html`

---

### Séance 2 — 2026-08-03 (suite)

#### Hero repensé — split layout
- [x] Nouveau layout deux colonnes : texte à gauche / photo à droite (`grid-template-columns: 1fr 380px`)
- [x] Photo de David intégrée : `assets/images/david-hero.jpg` (source : `Images/David/IMG_0836.jpeg`)
  - `object-fit: cover`, `object-position: center 18%`, `image-orientation: from-image` pour auto-rotation EXIF
  - Aspect ratio portrait 4:5 maintenu par `padding-top: 125%`
- [x] Badge flottant "Disponible en alternance" avec point vert pulsant (`hero__avail`)
- [x] Fond radial gradient bordeaux côté photo pour immersion (`radial-gradient`)
- [x] Responsive : photo passe au-dessus du texte en mobile (`order: -1`, `max-width: 190px`)
- [x] Titre hero réduit à `clamp(3rem, 7vw, 8.5rem)` pour cohabiter avec la photo

#### Dark mode complet
- [x] Token `--heading-color` ajouté (remplace les `color: var(--accent-deep)` sur les titres)
- [x] Bloc `[data-theme="dark"]` dans `global.css` :
  - `--bg: #0E0808` / `--surface: #170D0D` / `--surface-2: #221212`
  - `--text: #EDE8E5` / `--text-muted: #9E8787`
  - `--accent: #C85758` (bordeaux plus vif pour lisibilité sur fond sombre)
  - `--heading-color: #EDE8E5`
  - `--border: #271212`
- [x] `.about-teaser { background: #260A0A }` hardcodé (ne dépend plus de `--accent-deep`)
- [x] Nav dark mode : `rgba(14, 8, 8, 0.94)` au scroll, `rgba(14, 8, 8, 0.98)` en overlay mobile

#### Bouton thème dans la nav (toutes les pages)
- [x] Icône lune/soleil SVG inline dans un `<button class="nav__theme" id="themeToggle">`
- [x] Logique JS : `data-theme` sur `<html>`, persisté en `localStorage`
- [x] Light mode → icône lune visible ; dark mode → icône soleil visible
- [x] Appliqué sur les **11 fichiers HTML** via PowerShell batch
- [x] Structure nav restructurée : `<div class="nav__controls">` regroupe thème + hamburger

#### Bouton "Télécharger CV" dans la nav
- [x] `<a class="btn btn--sm btn--outline nav__cv-btn" download>` dans `nav__controls`
- [x] Caché en mobile (`display: none` à 768px) — le hero l'a déjà
- [x] Chemin corrigé `../assets/` pour les 7 pages case study (sous-dossier `projets/`)

#### Images intégrées
- [x] `assets/images/david-hero.jpg` — photo de David (plage, lunettes rouges)
- [x] `assets/images/cover-helie.jpg` — visuel Hélie Solution (salle + logo bleu)
  - Utilisé comme cover sur **toutes** les vignettes projet (temporaire pour les non-Hélie)
- [x] `assets/images/helie-brochure-1.png` — brochure commerciale recto
- [x] `assets/images/helie-brochure-2.png` — brochure commerciale verso
  - Intégrées dans `projets/helie-solution.html` section "Supports digitaux & print"
- [x] CSS ajouté : `.placeholder-img img { position: absolute; inset: 0; object-fit: cover; }`

---

## Prochaines étapes

### À faire — Images manquantes (projets)
- [ ] **SparkleCom** — remplacer `cover-helie.jpg` par un vrai visuel (créations Canva, posts)
- [ ] **MDP — Bridge Plus** — visuel du projet Bridge Plus
- [ ] **MoveX** — mockup Figma (capture d'écran ou export)
- [ ] **Ecuatrip** — mockup Figma ou capture site WordPress déployé
- [ ] **Vintage Eleven** — mockup Figma e-commerce
- [ ] **Diverses Créations** — export Photoshop / captures créations personnelles
- [ ] **Hélie — cartes de visite** — image des cartes de visite (si disponible)
- [ ] **Hélie — posts Instagram/LinkedIn** — captures des posts publiés
- [ ] **Hélie — audit SEO** — captures Odoo Analytics / Google My Business
- [ ] **Hélie — site web avant/après** — captures site heliesolution.fr

### À faire — Assets globaux
- [x] Photo de David → `assets/images/david-hero.jpg` ✓
- [ ] **CV PDF** → déposer dans `assets/cv-david-ducarme.pdf` (David doit fournir)
- [ ] **Email réel** → remplacer `david.ducarme@example.com` dans `contact.html`
- [ ] **URL LinkedIn** → confirmer `linkedin.com/in/david-ducarme` (vérifier le bon slug)
- [ ] **Favicon** → `assets/favicon.svg` ou `.ico`

### À faire — Pages manquantes
- [ ] `mentions-legales.html` (référencée dans tous les footers)
- [ ] `confidentialite.html` (référencée dans tous les footers)

### À faire — Finitions techniques
- [ ] Meta OG (Open Graph) pour partage social sur chaque page
- [ ] Test responsive sur mobile réel (surtout le hero split)
- [ ] Vérifier rotation photo David (`david-hero.jpg`) dans Chrome — si couchée, fournir version recadrée
- [ ] Test cross-browser (Chrome, Firefox, Safari)
- [ ] Optimisation images (convertir en WebP si possible)

### À faire — GitHub & Déploiement
- [x] Repo initialisé localement (`git init`, remote ajouté)
- [x] Commit initial créé (19 fichiers, 3 750 lignes)
- [ ] **Push GitHub bloqué — authentification manquante**
  - GitHub n'accepte plus les mots de passe, il faut un Personal Access Token (PAT)
  - **Option A (rapide) :** créer un PAT sur `github.com/settings/tokens/new` (scope : repo), puis :
    ```
    git remote set-url origin https://TON_TOKEN@github.com/mandarine28/david_ducarme.git
    git push -u origin main
    ```
  - **Option B (propre) :** installer GitHub CLI (`cli.github.com`) → `gh auth login`
- [ ] Choix hébergement (Vercel recommandé — gratuit, HTTPS auto, drag & drop du dossier)
- [ ] Nom de domaine (à confirmer avec David)
- [ ] Déploiement et tests en production

---

## Décisions & notes

| Date | Décision | Raison |
|---|---|---|
| 2026-08-03 | HTML/CSS/JS pur (pas de Next.js) | Simplicité, portabilité, pas de build step |
| 2026-08-03 | Approche squelette d'abord | Valider la structure avant d'intégrer les vrais visuels |
| 2026-08-03 | Passage dark → light mode | David a fourni une capture palette bordeaux / fond blanc |
| 2026-08-03 | Sen comme police display | Choix de David — bold, géométrique, impactante |
| 2026-08-03 | DM Sans comme corps | Complément humaniste, lisibilité, compatible Sen |
| 2026-08-03 | Section teaser bio en fond `#260A0A` | Seul bloc dark pour créer un rythme visuel fort sur la home |
| 2026-08-03 | Token `--heading-color` séparé de `--accent-deep` | `--accent-deep` reste fixe (#260A0A) pour le fond about-teaser ; `--heading-color` s'adapte au thème |
| 2026-08-03 | `nav__controls` wrapper pour regrouper CV + thème + hamburger | Space-between sur nav__inner répartit logo / liens / controls proprement |
| 2026-08-03 | Cover Hélie utilisée comme placeholder pour tous les projets | Évite les wireframes gris, le site parait fini visuellement dès maintenant |
| 2026-08-03 | Photo David : `object-position: center 18%` | iPhone capturait en paysage → focus sur la moitié haute pour centrer le visage |
