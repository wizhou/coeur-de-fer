# Composite (`composite/`)

Le module **Composite** regroupe les mixins de filtres graphiques (`functions/filter.less`), les mixins de transformations 2D/3D (`functions/transform.less`), l'animation `@keyframes rotate360` (`composite/animations.less`) et des classes utilitaires opt-in (`composite/utilities.less`).

---

## 1. Configuration (`config/composite.less`)

```less
@composite-options: {
  animations: true;
  utilities: true;
};

@composite: {
  blur: 4px;
  grayscale: 100%;
  sepia: 100%;
  invert: 100%;
  brightness: 110%;
  contrast: 120%;
  saturate: 150%;
  hue-rotate: 90deg;
  rotate: 45deg;
  scale: 1.05;
  translate: 0.5rem;
  animation-duration: 1.2s;
};
```

---

## 2. Classes utilitaires (`composite/utilities.less`)

* **Filtres** : `.blur`, `.grayscale`, `.sepia`, `.invert`, `.brightness`, `.contrast`, `.saturate`, `.hue-rotate`.
* **Transformations** : `.rotate`, `.scale`, `.translate-x`, `.translate-y`.
* **Animation** : `.rotate-360` (rotation continue respectant `@media (prefers-reduced-motion: reduce)`).

---

## 3. Mixins disponibles (`functions/filter.less` & `functions/transform.less`)

* **Filtres** : `.filter()`, `.blur()`, `.brightness()`, `.contrast()`, `.grayscale()`, `.hue-rotate()`, `.invert()`, `.opacity()`, `.saturate()`, `.sepia()`, `.drop-shadow(@ox, @oy, @blur, @color)`.
* **Transformations** : `.transform()`, `.matrix()`, `.matrix3d()`, `.perspective()`, `.rotate()`, `.rotate3d()`, `.rotateX()`, `.rotateY()`, `.rotateZ()`, `.scale()`, `.scale3d()`, `.scaleX()`, `.scaleY()`, `.scaleZ()`, `.skew()`, `.skewX()`, `.skewY()`, `.translate()`, `.translate3d()`, `.translateX()`, `.translateY()`, `.translateZ()`.
