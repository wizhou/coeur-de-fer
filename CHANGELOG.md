# Changelog

Toutes les modifications notables apportées à **Cœur-de-fer** sont consignées dans ce fichier.

Le format s'inspire de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) et le projet suit la gestion sémantique de version ([SemVer](https://semver.org/lang/fr/)).

---

## [2.3.0] — 2026-12-10

### Ajouté
- **Helpers CSS Grid (`config/layout.less`, `functions/layout.less`, `layout/grid.less`, `index.less`)** :
  - Ajout de l'option `@layout-options[grid]` (`true` par défaut) et des paramètres `@layout[grid-columns-total]` (`12`), `@layout[grid-min-col-width]` (`16rem`) et `@layout[grid-gap]` (`false`).
  - Ajout du conteneur `.grid`, des classes de colonnes répétées `.grid-col-1` à `.grid-col-12` (`grid-template-columns: repeat(N, 1fr)`), des grilles fluides `.grid-auto-fit` et `.grid-auto-fill` (`minmax(min(100%, @min-width), 1fr)`), des étendues `.grid-span-*` (`grid-column: span N`), `.grid-row-span-*` (`grid-row: span N`) et `.grid-col-full` (`grid-column: 1 / -1`), ainsi que leurs déclinaisons responsives sous `@media`.
  - Mise à jour de `docs/layout.md` et `README.md`.

---

## [2.2.4] — 2026-12-08

### Ajouté

- **Variante `.row-nowrap-{media}` (`layout/shell.less`)** : ajout des classes utilitaires maintenant `.row` en `nowrap` et repassant en `wrap` sous chaque point de rupture de `@media`.

---

## [2.2.3] — 2026-12-07

### Ajouté
- **Réinitialisation d'offset responsive `.{media}-no-offset` (`layout/columns.less`)** : ajout de la classe `.{media}-no-offset` (`margin-left: 0`) dans la boucle `@media` afin d'annuler un décalage de colonnes sur les points de rupture, accompagnée de la mise à jour de `docs/layout.md`.

---

## [2.2.2] — 2026-12-07

### Corrigé
- **Évaluation de `.color-scale(@color, @degree)` (`functions/color.less`)** : remplacement de l'accès dynamique `@color-scale[@@degree]` par des gardes explicites sur les degrés de l'échelle (`tonic`, `strong`, `vibrant`, `major`, `mediant`, `minor`, `minute`) afin d'éviter l'erreur `Could not evaluate variable call @color-scale` lors de la compilation LESS avec Parcel.

---

## [2.2.1] — 2026-12-07

### Ajouté
- **Classes utilitaires `flex-wrap` (`layout/flex.less`)** : ajout de `.flex-wrap`, `.flex-nowrap` et `.flex-wrap-reverse` ainsi que de leurs variantes par point de rupture (`@media`), accompagnées de la mise à jour de `docs/layout.md`.

---

## [2.2.0] — 2026-12-07

### Ajouté
- **Taille minimale configurable pour les titres (`config/typography.less`, `typography/headings.less`)** : ajout de `@headings[min-font-size]` (`1rem` par défaut, désactivable via `false`) appliqué via `max(...)` sur desktop et mobile.
- **Configuration du `flex-wrap` de `.row` (`config/layout.less`, `layout/shell.less`)** : ajout de la clé `@layout[row-wrap]` (`wrap` par défaut, surchargeable en `nowrap` / `wrap-reverse` ou désactivable via `false`).
- **Classes utilitaires `flex-wrap` (`layout/flex.less`)** : ajout de `.flex-wrap`, `.flex-nowrap` et `.flex-wrap-reverse` ainsi que de leurs variantes par point de rupture (`@media`).

---

## [2.1.0] — 2026-12-04

### Ajouté
- **Variante responsive pour les marges de `<li>` (`config/typography.less`, `typography/lists.less`)** : ajout de la map `@li-media-margins` (`tablet-top`, `tablet-bottom`, `mobile-top`, `mobile-bottom`) compatible avec Parcel / LESS et désactivable clé par clé via `false`.

---

## [2.0.0] — 2026-12-03

Refonte majeure de l'architecture LESS vers une approche modulaire en 11 couches, neutre par défaut, **desktop-first** et **opt-in**.

### Ajouté
- **Configuration granulaire (`config/`)** : cartes d'activation (`*-options`) et paramètres surchargeables par module (`color-scale`, `layout`, `typography`, `forms`, `tables`, `components`, `composite`, `boxes`, `utilities`, `responsive`).
- **Marges configurables pour `<li>` (`config/typography.less`, `typography/lists.less`)** : option `@typography-options[list-items]` et clés `@typography[list-item-margin-top]` / `@typography[list-item-margin-bottom]` (désactivables via `false`, avec remise à zéro verticale sur `.list-inline-item` / `.list-item`).
- **Marges configurables et responsives pour `<hr>` (`config/layout.less`, `layout/shell.less`)** : option `@layout-options[hr]`, paramètres `@layout[hr-margin-top]` / `@layout[hr-margin-bottom]` et map `@hr-media-margins` (`tablet-top`, `tablet-bottom`, `mobile-top`, `mobile-bottom`) avec désactivation possible via `false`.
- **Échelle d'intensité couleur (`config/color-scale.less`, `functions/color.less`)** : remplacement de l'ancien système de palette par le mixin `.color-scale(@color, @degree)` (`tonic`, `strong`, `vibrant`, `major`, `mediant`, `minor`, `minute`).
- **Thème global optionnel (`theme/theme.less`)** : base sobre orientée bleu ardoise / acier, désactivée par défaut dans `index.less` et configurable variable par variable (désactivation ciblée via `false`).
- **Module Utilitaires (`utilities/`)** :
  - Espacement (`utilities/spacing.less`) : `.m-*`, `.my-*`, `.mx-*`, `.mt-*`, `.mb-*`, `.p-*`, `.py-*`, `.px-*`, `.pt-*`, `.pb-*`, `.gap-*` basés sur `@spacing-scale`.
  - Affichage statique, visibilité dans le flux, débordement et accessibilité (`utilities/display.less`) : `.block`, `.inline`, `.inline-block`, `.flex`, `.inline-flex`, `.grid`, `.inline-grid`, `.contents`, `.flow-root`, `.hidden`, `.visible`, `.invisible`, `.overflow-*` et `.sr-only`.
- **Module Responsive (`responsive/`)** :
  - Bascules de `display` par point de rupture en desktop-first (`responsive/display.less`, opt-in via `@responsive-options[display]`) : `.block-tablet`, `.flex-mobile`, `.grid-mobile`, etc.
  - Visibilité conditionnelle (`responsive/visibility.less`) : `.show-*` et `.hide-*` générés depuis `@media`.
- **Utilitaires Composite et Boxes** : classes d'appoint configurables pour les filtres/transformations (`composite/utilities.less`) et les arrondis/dégradés (`boxes/utilities.less`).
- **Documentation complète (`docs/`) et dossier d'exemples (`examples/`)** : guides dédiés pour chaque module, refonte du `README.md` et page HTML de démonstration.
- **Outils dépôt & NPM (`package.json`, `.editorconfig`)** : passage en `v2.0.0`, configuration `exports` / `files` pour NPM et standardisation de l'éditeur.

### Modifié
- **Ordre de chargement (`index.less`)** : restructuration stricte en 11 couches (`config`, `functions`, `reset`, `layout`, `typography`, `components`, `composite`, `boxes`, `utilities`, `responsive`, `theme`).
- **Typographie (`typography/`)** :
  - Hiérarchie des titres réalignée avec `h1` comme titre le plus grand (`headings.less`).
  - Isolation des formulaires et des tableaux dans `components/forms.less` et `components/tables.less`.
  - Neutralisation des couleurs par défaut (`inherit` / `currentColor`) et ajout de `.uppercase` indépendante de `small`.
- **Composants (`components/`)** :
  - `.button` repensé comme classe utilitaire neutre sur `<button>` et `<a>`, avec `.button-theme(...)` sans dépendance aux anciennes variables de couleur.
  - `.figure-fixed` piloté par la variable configurable `@components[figure-fixed-height]`.
  - `.paper` rendu optionnel (`false` par défaut) et `.tooltip` standardisé en pastille positionnée en coin.
- **Accessibilité** : ajout de `:focus-visible` dans `reset/reset.less` et prise en compte de `prefers-reduced-motion` pour l'animation `rotate360`.

### Supprimé
- Suppression de l'ancien système global de couleurs (`@colors`, `@tints`, `.get-color(...)`) et des dépendances Sass résiduelles (`$background-color` dans `.button-theme`).
- Suppression de la carte `@fonts` inutilisée dans la configuration typographique.
- Retrait des styles imposés sur le `<footer>` dans `layout/shell.less`.

### Corrigé
- Correction des noms de variables dans le mixin `.drop-shadow(...)` (`@ox`, `@oy` au lieu de `@offset-x`, `@offset-y`).
- Correction de `.justify-content-evenly` dans `layout/flex.less`.
- Suppression de `white-space: nowrap` sur `.form-element` pour éviter les débordements horizontaux sur `<textarea>`.
