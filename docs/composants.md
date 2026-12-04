# Composants (`components/`)

Le module **Composants** fournit des briques d'interface neutres et réutilisables : boutons utilitaires, médias/figures et superpositions légères.

---

## 1. Configuration (`config/components.less`)

```less
@components-options: {
  buttons: true;
  figure: true;
  shadow: true;
  tooltip: true;
  paper: false;
};

@components: {
  radius: 0.2em;
  border-color: currentColor;
  figure-fixed-height: 530px;
  shadow-color: currentColor;
  shadow-angle: 35deg;
  shadow-opacity: 0.1;
};
```

---

## 2. Boutons (`components/buttons.less` & `functions/components.less`)

La classe `.button` s'utilise aussi bien sur un `<button>` que sur un `<a>`.

* **Variantes de disposition** : `.button-inline`, `.button-inline-block`, `.button-block`, `.button-unmarged`.
* **Variantes de forme et style** : `.button-square`, `.button-circle`, `.button-tag` (`.button-tag-strict`), `.button-clean`, `.button-link`, `.button-icon` (avec état `.is-loading` pour `.icon-loading`).
* **Mixin `.button-theme(...)`** : permet de créer facilement une variante colorée locale dans votre projet (`@bg`, `@color`, `@border`, `@hover-bg`, `@hover-color`, `@hover-border`).

---

## 3. Figures et médias (`components/figure.less`)

* **`img`** : fluide par défaut (`max-width: 100%; height: auto;`) avec support des classes `.lazyload` et `.lazyloaded`.
* **`.figure`** : conteneur d'image avec légende `figcaption` / `.figcaption` préfixée d'un tiret cadratin.
  * **`.figure-marged`** : ajoute des marges verticales (`2rem`).
  * **`.figure-rounded`** : arrondit les angles (`0.3rem`).
  * **`.figure-fixed`** : cadre de hauteur configurable via `@components[figure-fixed-height]` (`530px` par défaut) avec image recadrée en couverture et légende superposée en bas.

---

## 4. Superpositions (`components/overlays.less`)

* **`.shadow`** : calque dégradé superposé généré par `.build-shadow(...)`.
* **`.tooltip`** : petite pastille/indicateur positionné en coin supérieur droit (`top: -0.5em; right: -0.5em;`).
* **`.paper`** : calque circulaire d'expansion (désactivé par défaut via `@components-options[paper]: false`).
