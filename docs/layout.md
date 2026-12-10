# Layout et grille (`layout/`)

Le module **Layout** définit la coquille structurelle du site (`.layout`, `.flow`, `.aperture`, `.section`, `.row`), la grille en colonnes Flexbox (`.col-*`, `.offset-col-*`, `.{media}-no-offset`), le système de grille CSS Grid (`.grid`, `.grid-col-*`, `.grid-auto-fit`, `.grid-auto-fill`, `.grid-span-*`, `.grid-row-span-*`, `.grid-col-full`), les marges configurables de `<hr>`, ainsi que des classes utilitaires Flexbox.

---

## 1. Fichiers du module

* **`config/layout.less`** : options d'activation (`@layout-options`), paramètres structurels (`@layout`), marges responsive de `<hr>` (`@hr-media-margins`), points de rupture (`@media`) et échelle `@zindex`.
* **`functions/layout.less`** : mixins `.layout()`, `.generate-columns()`, `.column-self()`, `.generate-grid-columns()`, `.generate-grid-spans()`, `.generate-grid-fluid()` et helpers Flexbox (`.flex-container()`, `.flex-center()`, `.flex-baseline()`, `.flex-normal()`).
* **`layout/shell.less`** : coquille de page, conteneurs structurels (`flex-wrap` de `.row` piloté par `@layout[row-wrap]`, variantes `.row-nowrap-{media}`) et marges de `<hr>`.
* **`layout/columns.less`** : génération des colonnes Flexbox desktop et par point de rupture (`tablet`, `mobile`), plus `.{media}-no-offset`.
* **`layout/grid.less`** : conteneur `.grid`, colonnes répétées (`.grid-col-*`), grilles fluides (`.grid-auto-fit`, `.grid-auto-fill`), étendues (`.grid-span-*`, `.grid-row-span-*`, `.grid-col-full`) et leurs déclinaisons par point de rupture (`@media`).
* **`layout/flex.less`** : classes utilitaires d'alignement, de direction et de retour à la ligne Flexbox.

---

## 2. Configuration (`config/layout.less`)

```less
@layout-options: {
  shell: true;
  columns: true;
  grid: true;
  flex-utilities: true;
  hr: true;
};

@layout: {
  max-width: 960px;
  columns-name: col-;
  columns-total: 12;
  columns-halfgap: false;
  grid-columns-total: 12;
  grid-min-col-width: 16rem;
  grid-gap: false;
  row-wrap: wrap;
  aperture: 1rem;
  marge: 1rem;
  section-padding: 3rem;
  rule-color: currentColor;
  hr-margin-top: 1.5rem;
  hr-margin-bottom: 1.5rem;
};

@hr-media-margins: {
  tablet-top: 1.25rem;
  tablet-bottom: 1.25rem;
  mobile-top: 1rem;
  mobile-bottom: 1rem;
};

@media: {
  tablet: 760px;
  mobile: 500px;
};
```

---

## 3. Coquille et conteneurs (`layout/shell.less`)

* **`.layout`** : conteneur racine (`min-height: 100vh`, `display: flex`, `flex-direction: column`, `box-sizing: border-box` sur tous les descendants).
* **`.flow`** : centre le contenu et limite sa largeur à `@layout[max-width]` (`.flow-uncentered` annule le centrage automatique).
* **`.aperture`** : ajoute des marges latérales internes (`@layout[aperture]`).
* **`.section`** : espacement vertical de section (`@layout[section-padding]`), réduit automatiquement sur `tablet` (`0.75x`) et `mobile` (`0.5x`).
* **`.row`** : conteneur flex (`display: flex; width: 100%;`) dont le retour à la ligne est piloté par `@layout[row-wrap]` (`wrap` par défaut ; accepte `nowrap`, `wrap-reverse` ou `false` pour ne pas émettre `flex-wrap`).
* **`.row-nowrap-{media}`** : maintient `flex-wrap: nowrap` au-dessus du point de rupture et repasse en `flex-wrap: wrap` sous `@media[tablet]` ou `@media[mobile]`.
* **`.rule`** : filet horizontal de séparation (`border-top: 1px solid @layout[rule-color]`).
* **`.marge` / `.interspace`** : espacements verticaux structurels.

---

## 4. Marges et comportement responsive de `<hr>` (`layout/shell.less`)

Lorsque `@layout-options[hr]` est activé (`true`), les marges verticales de base de `<hr>` suivent `@layout[hr-margin-top]` et `@layout[hr-margin-bottom]`.

La map optionnelle `@hr-media-margins` permet d'ajuster ces marges sur `tablet` et `mobile` :

```less
@hr-media-margins: {
  tablet-top: 1.25rem;
  tablet-bottom: 1.25rem;
  mobile-top: 1rem;
  mobile-bottom: 1rem;
};
```

* Passer une valeur à `false` (dans `@layout` ou dans `@hr-media-margins`) évite d'émettre la propriété correspondante.
* Mettre `@layout-options[hr]: false;` désactive les marges configurables de `<hr>`.

---

## 5. Grille en colonnes Flexbox (`layout/columns.less`)

Génère les largeurs proportionnelles basées sur `@layout[columns-total]` (`12` par défaut) et le préfixe `@layout[columns-name]` (`col-` par défaut) :

* **Desktop** : `.col-1` à `.col-12` et `.offset-col-1` à `.offset-col-12`.
* **Tablette (`<= @media[tablet]`)** : `.tablet-col-1` à `.tablet-col-12`, `.offset-tablet-col-1` à `.offset-tablet-col-12` et `.tablet-no-offset` (`margin-left: 0`).
* **Mobile (`<= @media[mobile]`)** : `.mobile-col-1` à `.mobile-col-12`, `.offset-mobile-col-1` à `.offset-mobile-col-12` et `.mobile-no-offset` (`margin-left: 0`).

---

## 6. Grille CSS Grid (`layout/grid.less`)

Lorsque `@layout-options[grid]` vaut `true`, Cœur-de-fer expose un ensemble léger de helpers CSS Grid (compatible avec les utilitaires `.gap-*` de `utilities/spacing.less`) :

* **Conteneur `.grid`** : applique `display: grid;` (ainsi que `gap: @layout[grid-gap];` si `@layout[grid-gap]` est différent de `false`).
* **Colonnes répétées (`.grid-col-1` à `.grid-col-12`)** : générées jusqu'à `@layout[grid-columns-total]` (`12` par défaut) avec `grid-template-columns: repeat(N, 1fr);`.
* **Grilles fluides (`.grid-auto-fit`, `.grid-auto-fill`)** : utilisent `grid-template-columns: repeat(auto-fit | auto-fill, minmax(min(100%, @layout[grid-min-col-width]), 1fr));` (`16rem` par défaut) afin de créer des grilles adaptatives sans débordement sur écran étroit.
* **Étendue sur colonnes et lignes** :
  * `.grid-span-1` à `.grid-span-12` : `grid-column: span N;`
  * `.grid-row-span-1` à `.grid-row-span-12` : `grid-row: span N;`
  * `.grid-col-full` : `grid-column: 1 / -1;` (occupe toute la largeur de la grille).
* **Déclinaisons responsives (`@media`)** : toutes ces classes disposent de leurs variantes préfixées par point de rupture (`.tablet-grid-col-*`, `.mobile-grid-col-*`, `.tablet-grid-auto-fit`, `.mobile-grid-auto-fill`, `.tablet-grid-span-*`, `.mobile-grid-span-*`, `.tablet-grid-row-span-*`, `.mobile-grid-row-span-*`, `.tablet-grid-col-full`, `.mobile-grid-col-full`).

#### Exemple d'utilisation

```html
<div class="grid grid-col-4 tablet-grid-col-2 mobile-grid-col-1 gap-md">
  <article class="grid-span-2 mobile-grid-col-full">Élément mis en avant</article>
  <article>Élément 2</article>
  <article>Élément 3</article>
</div>

<div class="grid grid-auto-fit gap-md">
  <article>Carte fluide 1</article>
  <article>Carte fluide 2</article>
  <article>Carte fluide 3</article>
</div>
```

---

## 7. Utilitaires Flexbox (`layout/flex.less`)

Activés via `@layout-options[flex-utilities]: true` :

* **Direction (`flex-direction`)** : `.flex-direction-row`, `.flex-direction-row-reverse`, `.flex-direction-column`, `.flex-direction-column-reverse`.
* **Retour à la ligne (`flex-wrap`)** : `.flex-wrap`, `.flex-nowrap`, `.flex-wrap-reverse` (et leurs déclinaisons `.flex-wrap-{media}`, `.flex-nowrap-{media}`, `.flex-wrap-reverse-{media}` selon `@media`).
* **Justification (`justify-content`)** : `.justify-content-start`, `.justify-content-end`, `.justify-content-center`, `.justify-content-between`, `.justify-content-around`, `.justify-content-evenly`.
* **Alignement (`align-items` / `align-self`)** : `.align-items-{start|end|center|baseline|stretch}` et `.align-self-{auto|start|end|center|baseline|stretch}`.