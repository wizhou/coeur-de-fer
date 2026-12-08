# Layout et grille (`layout/`)

Le module **Layout** définit la coquille structurelle du site (`.layout`, `.flow`, `.aperture`, `.section`, `.row`), la grille en colonnes responsive (`.col-*`, `.offset-col-*`), les marges configurables de `<hr>`, ainsi que des classes utilitaires flexbox.

---

## 1. Fichiers du module

* **`config/layout.less`** : options d'activation (`@layout-options`), paramètres structurels (`@layout`, incluant `row-wrap` pour `.row`), marges responsive de `<hr>` (`@hr-media-margins`), points de rupture (`@media`) et échelle `@zindex`.
* **`functions/layout.less`** : mixins `.layout()`, `.generate-columns()`, `.column-self()` et helpers flexbox (`.flex-container()`, `.flex-center()`, `.flex-baseline()`, `.flex-normal()`).
* **`layout/shell.less`** : coquille de page, conteneurs structurels (`flex-wrap` de `.row` piloté par `@layout[row-wrap]`) et marges de `<hr>`.
* **`layout/columns.less`** : génération des colonnes desktop et par point de rupture (`tablet`, `mobile`).
* **`layout/flex.less`** : classes utilitaires d'alignement et de direction flexbox.

---

## 2. Configuration (`config/layout.less`)

```less
@layout-options: {
  shell: true;
  columns: true;
  flex-utilities: true;
  hr: true;
};

@layout: {
  max-width: 960px;
  columns-name: col-;
  columns-total: 12;
  columns-halfgap: false;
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
* **`.rule`** : filet horizontal de séparation (`border-top: 1px solid @layout[rule-color]`).
* **`.marge`** / **`.interspace`** : espacements verticaux structurels.
* **`.row-nowrap-{media}`** : applique `flex-wrap: nowrap;` sur `.row` et repasse en `flex-wrap: wrap;` sous `@media[{media}]` (ex. `.row-nowrap-tablet`, `.row-nowrap-mobile`).

---

## 4. Marges et comportement responsive de `<hr>` (`layout/shell.less`)

Lorsque `@layout-options[hr]` est activé (`true`), les marges verticales de base de `<hr>` suivent `@layout[hr-margin-top]` et `@layout[hr-margin-bottom]`.

La map optionnelle `@hr-media-margins` permet d'ajuster ces marges sur `tablet` et `mobile` (si ces points de rupture sont définis dans `@media`) :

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

## 5. Grille en colonnes (`layout/columns.less`)

Génère automatiquement les classes `.col-1` à `.col-12` et `.offset-col-1` à `.offset-col-12`, ainsi que leurs déclinaisons par point de rupture en desktop-first :

* **Tablette (`<= 760px` / selon `@media`)** : `.tablet-col-1` à `.tablet-col-12`, `.offset-tablet-col-1` à `.offset-tablet-col-12` et `.tablet-no-offset` (`margin-left: 0`)
* **Mobile (`<= 500px` / selon `@media`)** : `.mobile-col-1` à `.mobile-col-12`, `.offset-mobile-col-1` à `.offset-mobile-col-12` et `.mobile-no-offset` (`margin-left: 0`)

```html
<div class="row">
  <div class="col-8 tablet-col-12">Colonne principale</div>
  <div class="col-4 tablet-col-12">Colonne secondaire</div>
</div>
```

---

## 6. Utilitaires Flexbox (`layout/flex.less`)

* **Direction** : `.flex-direction-row`, `.flex-direction-row-reverse`, `.flex-direction-column`, `.flex-direction-column-reverse`
* **Justification (`justify-content`)** : `.justify-content-start`, `.justify-content-end`, `.justify-content-center`, `.justify-content-between`, `.justify-content-around`, `.justify-content-evenly`
* **Alignement (`align-items`)** : `.align-items-start`, `.align-items-end`, `.align-items-center`, `.align-items-baseline`, `.align-items-stretch`
* **Auto-alignement (`align-self`)** : `.align-self-auto`, `.align-self-start`, `.align-self-end`, `.align-self-center`, `.align-self-baseline`, `.align-self-stretch`
* **Retour à la ligne (`flex-wrap`)** : `.flex-wrap`, `.flex-nowrap`, `.flex-wrap-reverse` (et leurs déclinaisons `.flex-wrap-{media}`, `.flex-nowrap-{media}`, `.flex-wrap-reverse-{media}` selon `@media`).
