# Typographie (`typography/`)

Le module **Typographie** établit une échelle modulaire fluide, des règles neutres par défaut (`currentColor` / `inherit`) et des utilitaires sémantiques pour les titres, paragraphes, listes et citations.

---

## 1. Fichiers du module

* **`config/typography.less`** : options d'activation (`@typography-options`), ratios musicaux (`@type-ratios`), paramètres de base (`@typography`), configuration des titres (`@headings`) et échelle des paragraphes (`@paragraph-sizes`).
* **`functions/typography.less`** : mixin `.scale-type(@exponent, @base, @ratio)` exposant la taille calculée dans `@result`.
* **`typography/base.less`** : base `html` / `body`, styles inline (`strong`, `em`, `small`, `mark`, `del`, `ins`, `sup`, `sub`), blocs de code (`pre`, `code`, `kbd`), liens (`a`, `.link`) et césure (`.hyphens`, `.no-hyphens`).
* **`typography/headings.less`** : hiérarchie `h1` à `h6` et `.h1` à `.h6` (`h1` étant le plus grand), plus `.headings-unmarged*`.
* **`typography/paragraphs.less`** : `p`, `.paragraph`, `.paragraph-no-margin` et les variantes d'échelle (`.pearl`, `.small-print`, `.cicero`, `.lead`, `.headline`, `.parangon`, `.canon`).
* **`typography/lists.less`** : `ul`, `ol`, `dl` et utilitaires `.list-unstyled`, `.list-inline`, `.list-no-padding`.
* **`typography/blockquote.less`** : `blockquote` et `.blockquote-footer`.

---

## 2. Échelle modulaire et ratios (`config/typography.less`)

```less
@typography: {
  site-font-size: 16px;
  base-font-size: 1.065rem;
  base-line-height: calc(4px + 2ex + 4px);
  base-margin: 0.65em;
  base-type-ratio: @type-ratios[perfectFourth];
  mobile-type-ratio: @type-ratios[majorThird];
};
```

Sur mobile (`<= @media[mobile]`), les titres et variantes de paragraphes basculent automatiquement sur `@typography[mobile-type-ratio]` pour éviter les titres démesurés sur petit écran.

---

## 3. Titres et paragraphes

* **Titres (`h1`–`h6` et `.h1`–`.h6`)** : `h1` utilise l'exposant `@headings[base-exponent]` (`4` par défaut) et chaque niveau suivant décrémente d'un cran jusqu'à `h6` (`-1`).
* **Variantes de paragraphes** :
  * `.canon` (`+4`), `.parangon` (`+3`), `.headline` (`+2`), `.lead` (`+1`)
  * `.cicero` (`0`, taille de base)
  * `.small-print` (`-1`), `.pearl` (`-2`)
* **Classe utilitaire `.uppercase`** : disponible indépendamment de `small` / `.small`.
