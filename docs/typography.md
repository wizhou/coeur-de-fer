# Typographie (`typography/`)

Le module **Typographie** établit une échelle modulaire fluide, des règles neutres par défaut (`currentColor` / `inherit`) et des utilitaires sémantiques pour les titres, paragraphes, listes et citations.

---

## 1. Fichiers du module

* **`config/typography.less`** : options d'activation (`@typography-options`), ratios musicaux (`@type-ratios`), paramètres de base (`@typography`), marges responsive des `<li>` (`@li-media-margins`), configuration des titres (`@headings`, incluant `min-font-size`) et échelle des paragraphes (`@paragraph-sizes`).
* **`functions/typography.less`** : mixin `.scale-type(@exponent, @base, @ratio)` exposant la taille calculée dans `@result`.
* **`typography/base.less`** : base `html` / `body`, styles inline (`strong`, `em`, `small`, `mark`, `del`, `ins`, `sup`, `sub`), blocs de code (`pre`, `code`, `kbd`), liens (`a`, `.link`) et césure (`.hyphens`, `.no-hyphens`).
* **`typography/headings.less`** : hiérarchie `h1` à `h6` et `.h1` à `.h6` (`h1` étant le plus grand), plus `.headings-unmarged*`.
* **`typography/paragraphs.less`** : `p`, `.paragraph`, `.paragraph-no-margin` et les variantes d'échelle (`.pearl`, `.small-print`, `.cicero`, `.lead`, `.headline`, `.parangon`, `.canon`).
* **`typography/lists.less`** : `ul`, `ol`, `dl`, marges de base et responsives des éléments `<li>` (`@typography-options[list-items]`, `list-item-margin-top`, `list-item-margin-bottom`, `@li-media-margins`) et utilitaires `.list-unstyled`, `.list-inline`, `.list-no-padding`.
* **`typography/blockquote.less`** : `blockquote` et `.blockquote-footer`.

---

## 2. Échelle modulaire et ratios (`config/typography.less`)

```less
@typography-options: {
  base: true;
  headings: true;
  paragraphs: true;
  lists: true;
  list-items: true;
  blockquote: true;
};

@typography: {
  site-font-size: 16px;
  base-font-size: 1.065rem;
  base-line-height: calc(4px + 2ex + 4px);
  base-margin: 0.65em;
  list-item-margin-top: false;
  list-item-margin-bottom: 0.25em;
  base-type-ratio: @type-ratios[perfectFourth];
  mobile-type-ratio: @type-ratios[majorThird];
};

@li-media-margins: {
  tablet-top: false;
  tablet-bottom: 0.2em;
  mobile-top: false;
  mobile-bottom: 0.15em;
};
```

Sur mobile (`<= @media[mobile]`), les titres et variantes de paragraphes basculent automatiquement sur `@typography[mobile-type-ratio]` pour éviter les titres démesurés sur petit écran.

---

## 3. Listes et marges des éléments `<li>` (`typography/lists.less`)

* **Marges configurables de `<li>`** : lorsque `@typography-options[list-items]` est activé (`true`), les marges verticales des `<li>` sont pilotées par `@typography[list-item-margin-top]` et `@typography[list-item-margin-bottom]` (mettre `false` désactive la marge correspondante).
* **Variante responsive (`@li-media-margins`)** : permet d'ajuster `top` et `bottom` sur `tablet` et `mobile` (si ces points de rupture sont définis dans `@media`), en passant la valeur souhaitée ou `false` pour ne pas émettre la règle.
* **Listes en ligne (`.list-inline-item`, `.list-item`)** : les marges verticales sont remises à `0` afin de préserver l'alignement horizontal.
* **Utilitaires de liste** : `.list-unstyled`, `.list-inline`, `.list-no-padding`.

---

## 4. Titres et paragraphes

* **Titres (`h1`–`h6` et `.h1`–`.h6`)** : `h1` utilise l'exposant `@headings[base-exponent]` (`4` par défaut) et chaque niveau suivant décrémente d'un cran jusqu'à `h6` (`-1`). Le paramètre `@headings[min-font-size]` (`1rem` par défaut) impose une taille minimale via `max(...)` sur desktop et mobile (désactivable avec `false`).
* **Variantes de paragraphes** :
  * `.canon` (`+4`), `.parangon` (`+3`), `.headline` (`+2`), `.lead` (`+1`)
  * `.cicero` (`0`, taille de base)
  * `.small-print` (`-1`), `.pearl` (`-2`)
* **Classe utilitaire `.uppercase`** : disponible indépendamment de `small` / `.small`.

