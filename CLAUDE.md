# CLAUDE.md — Ancré dans la peau

Instructions de développement pour Claude. Lire avant de modifier quoi que ce soit.

---

## Stack technique

- **HTML/CSS/JS Vanilla** — zéro framework, zéro bundler
- **Pages** : `index.html` (accueil, tout-en-un), `artiste.html` (inscription artiste, FR/EN), `confidentialite.html` (Loi 25)
- **Hébergement** : **GitHub Pages** depuis la branche `main` (fichier `CNAME`). Un push/merge sur `main` publie immédiatement. Netlify n'est PAS en production.
- **Repo GitHub** : `mathieudufour06-svg/ancre-site`. Travailler sur une branche + PR; ne jamais pousser directement sur `main` sans accord de Matty.
- **Domaine** : ancredanslapeau.ca
- **Base de données** : Supabase, projet `aulmzckrayfilbhakmik`. Les artistes sont lus depuis la table `artistes` (RLS : actifs seulement, colonnes publiques). Les inscriptions sont écrites dans `inscriptions_artistes` (insertion anonyme seulement, `statut='nouveau'`).
- **Formulaires** : JS + Supabase REST. Le succès ne s'affiche que sur HTTP 201. Netlify Forms ne fonctionne pas sur GitHub Pages : ne pas l'utiliser.
- **Mesure d'audience** : GA4 chargé seulement après consentement (bandeau Loi 25).
- **Carte** : Leaflet.js + tuiles CartoDB Dark (`dark_all`)
- **Analytics** : GA4 `G-14D6EFLX0H`

---

## Design system — CSS variables

```css
--ink:       #0A0A0A   /* fond principal */
--ink-2:     #111111
--ink-3:     #181614
--ink-4:     #201D1A
--gold:      #C8A96E   /* accent principal */
--gold-hi:   #E2C07A
--gold-dim:  #9A7F52
--gold-glow: rgba(200,169,110,.18)
--ivory:     #F5F0E8   /* texte principal */
--ash:       #8A847A   /* texte secondaire */
--ash-2:     #5A554F
--border:    #272320
--border-2:  #353028
```

**Typographie :**
- Titres : `Playfair Display` (serif, élégant)
- Corps : `DM Sans` (lisible, moderne)
- Labels/mono : `Space Mono` (technique, petite taille, letter-spacing élevé)

---

## Règles UI absolues

1. **Jamais de blanc pur** (`#fff`) ni de noir pur (`#000`) — utiliser les variables
2. **Jamais de design plat** — toujours `box-shadow`, `backdrop-filter: blur()`, gradients radiaux
3. **Grain de texture** obligatoire sur `body::before` (SVG fractalNoise, opacity .025)
4. **Logo** : filigrane en hero (opacity 3–6%), jamais opaque en fond
5. **Boutons primaires** : fond `--gold`, texte `--ink`, font `Space Mono`, `letter-spacing: .18em`, `text-transform: uppercase`
6. **Boutons secondaires** : transparent, border `--border-2`, hover → `--ash`
7. **Inputs** : fond `--ink-3`, border `--border-2`, focus → border `--gold-dim` + `box-shadow 0 0 0 3px var(--gold-glow)`
8. **Radius** : 0 partout (style carré/luxe), sauf cercles (pilules nav, dots)
9. **Animations** : toujours `cubic-bezier(.2,.8,.2,1)`, jamais `ease` générique

---

## Règles carte Leaflet

- Tiles : CartoDB Dark (`https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png`)
- Toujours appeler `lfMap.invalidateSize()` après 80ms quand le panel devient visible
- `fitBounds` uniquement à l'ouverture initiale (`resetView = true`), jamais sur les filtres
- Pins : `L.divIcon` avec classe `.lf-pin` + `.lf-pin-inner` (gold glow)

---

## Conventions de code

- Variables globales : `ARTISTS`, `lfMap`, `lfMarkers`, `filtered`, `curView`, `activeId`
- Fonctions clés : `applyFilters()`, `setView(v)`, `initMap()`, `updateMap(resetView)`, `selectArtist(id)`
- Bilingue FR/EN : IDs avec suffixe `-fr` / `-en`, toggles via `setLang('fr'|'en')`
- Données du formulaire artiste : les valeurs stockées (région, styles, disponibilité) restent en français même en mode EN
- Le logo (SVG base64 dans le HTML) ne se modifie jamais

---

## À ne JAMAIS faire

- Ajouter jQuery, Bootstrap, ou tout autre framework CSS/JS
- Utiliser `#000` ou `#fff` directement
- Appeler `fitBounds()` sur chaque filtre (lag UX)
- Oublier `invalidateSize()` sur la carte
- Mettre des images Unsplash dark (tatouages sur peau sombre = zone noire) — utiliser Picsum ou images vérifiées
- Push sur `main` sans tester sur `v2` d'abord (sauf urgence)
- Supprimer la texture grain `body::before`

---

## Données artistes

Aucun profil fictif. `ARTISTS` est rempli au chargement depuis Supabase (voir `loadArtists`). Pas de notes ni de badges inventés : seuls `verifie` et `emergent` viennent de la base.

---

## Déploiement

```bash
git checkout -b ma-branche
# ... modifications + tests ...
git push -u origin ma-branche   # ouvrir une PR; la branche ne publie rien
# Merge de la PR dans main = publication GitHub Pages (~1 min)
```

Retour arrière : l'étiquette `pre-audit-2026-11-18` pointe vers la version d'avant la Phase 1.
Ne jamais écrire de jeton ou de clé secrète dans ce dépôt (la clé `sb_publishable_…` est publique par conception).
