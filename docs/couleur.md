# Couleur et thème (`config/color-scale.less`, `functions/color.less`, `theme/theme.less`)

**Cœur-de-fer** adopte une approche neutre par défaut : aucun système rigide de couleurs globales (`@colors`, `@tints`, `.get-color`) n'est imposé aux composants. La couleur se gère à deux niveaux complémentaires :

1. **Une échelle d'intensité harmonique** (`.color-scale(...)`) pour décliner les couleurs propres à votre projet.
2. **Un thème global optionnel** (`theme/theme.less`) proposant une base sobre orientée bleu ardoise / acier, inspirée de l'identité de Cœur-de-fer.

---

## 1. Échelle d'intensité (`config/color-scale.less` & `functions/color.less`)

La carte `@color-scale` définit sept degrés d'intensité, du plus saturé au plus clair :

* `tonic` (`saturate 45% relative`)
* `strong` (`saturate 30% relative`)
* `vibrant` (`saturate 15% relative`)
* `major` (couleur de base inchangée)
* `mediant` (`desaturate 15%`)
* `minor` (`tint 45%`)
* `minute` (`tint 70%`)

### Utilisation du mixin `.color-scale(@color, @degree)`

Le mixin calcule la teinte dérivée et l'expose dans `@result` :

```less
@brand-accent: #e11d48;

.badge-accent {
  background-color: .color-scale(@brand-accent, minute)[@result];
  color: .color-scale(@brand-accent, strong)[@result];
  border: 1px solid .color-scale(@brand-accent, minor)[@result];
}
```

---

## 2. Thème global optionnel (`theme/theme.less`)

Le fichier `theme/theme.less` est laissé en option dans `index.less` (commenté par défaut) afin de préserver la neutralité du framework lorsque vous intégrez un design existant.

### Variables configurables

```less
@theme-bg:           #f4f7fa;
@theme-text:         #2d3b42;
@theme-link:         #2563eb;
@theme-border:       #cbd5e1;
@theme-rule:         #cbd5e1;
@theme-selection-bg: #dbeafe;
@theme-selection-fg: #1e3a8a;
```

* **Activation** : décommentez `@import (less) 'theme/theme';` dans `index.less` ou importez `theme/theme.less` dans votre feuille principale.
* **Désactivation ciblée** : passez n'importe quelle variable à `false` (par exemple `@theme-link: false;`) pour ne pas émettre la règle CSS correspondante.
