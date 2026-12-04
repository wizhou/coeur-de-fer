# Responsive (`responsive/`)

Le module **Responsive** regroupe les classes utilitaires pilotées par la carte `@media` (`tablet`, `mobile`, etc.) afin de gérer le masquage, l'affichage conditionnel et les bascules de mode d'affichage selon la largeur d'écran, selon l'approche **desktop-first** de **Cœur-de-fer**.

---

## 1. Configuration (`config/responsive.less`)

```less
@responsive-options: {
  visibility: true;
  display: false; // opt-in pour générer .block-tablet, .flex-mobile, etc.
};
```

---

## 2. Bascules de `display` par point de rupture (`responsive/display.less`)

Lorsque `@responsive-options[display]` vaut `true`, chaque point de rupture génère sous son seuil (`max-width: @media-size`) les classes `.block-{media}`, `.inline-{media}`, `.inline-block-{media}`, `.flex-{media}`, `.inline-flex-{media}`, `.grid-{media}`, `.inline-grid-{media}`, `.contents-{media}`, `.flow-root-{media}` et `.hidden-{media}`.

---

## 3. Visibilité conditionnelle (`responsive/visibility.less`)

* **`.hide-{media}`** : masque l'élément dès que la largeur d'écran est `<= @media-size` (desktop-first).
* **`.show-{media}`** : masque l'élément au-dessus de `@media-size` (`min-width: @media-size`) et le laisse visible en dessous.
