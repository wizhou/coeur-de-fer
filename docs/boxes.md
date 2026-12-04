# Boxes (`boxes/`)

Le module **Boxes** fournit des mixins et des classes utilitaires pour gérer les arrondis par coin ou par côté ainsi que les dégradés CSS.

---

## 1. Configuration (`config/boxes.less`)

```less
@boxes-options: {
  utilities: true;
};

@boxes: {
  radius: 0.25rem;
  gradient-type: linear;
  gradient-dir: to bottom;
  gradient-colors: ~"transparent, currentColor";
};
```

---

## 2. Classes utilitaires (`boxes/utilities.less`)

* **Arrondis par coin** : `.rounded-tl`, `.rounded-tr`, `.rounded-br`, `.rounded-bl`.
* **Arrondis par côté** : `.rounded-top`, `.rounded-right`, `.rounded-bottom`, `.rounded-left`.
* **Dégradé par défaut** : `.gradient-box`.

---

## 3. Mixins disponibles (`functions/boxes.less`)

* `.border-radius(@corner, @unit)` (`'tl'`, `'tr'`, `'br'`, `'bl'`, ou `null` pour les quatre coins).
* `.border-radius-top-box(@unit)`, `.border-radius-right-box(@unit)`, `.border-radius-bottom-box(@unit)`, `.border-radius-left-box(@unit)`.
* `.gradient(@type; @colors; @dir)`.
