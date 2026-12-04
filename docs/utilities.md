# Utilitaires d'espacement et d'affichage (`utilities/`)

Le module **Utilitaires** fournit des classes d'appoint légères pour ajuster rapidement les marges, les espacements internes, les gouttières, le mode d'affichage statique, la visibilité dans le flux, le débordement et l'accessibilité visuelle.

---

## 1. Configuration (`config/utilities.less`)

```less
@utilities-options: {
  spacing: true;
  display: true;
  overflow: true;
  a11y: true;
};

@spacing-scale: {
  none: 0;
  xs: 0.25rem;
  sm: 0.5rem;
  md: 1rem;
  lg: 1.5rem;
  xl: 2.5rem;
};
```

---

## 2. Espacement (`utilities/spacing.less`)

Chaque clé de `@spacing-scale` (`none`, `xs`, `sm`, `md`, `lg`, `xl`) génère :

* **Marges extérieures** : `.m-{clé}`, `.my-{clé}`, `.mx-{clé}`, `.mt-{clé}`, `.mb-{clé}`.
* **Marges intérieures** : `.p-{clé}`, `.py-{clé}`, `.px-{clé}`, `.pt-{clé}`, `.pb-{clé}`.
* **Gouttières (`gap`)** : `.gap-{clé}`.

---

## 3. Affichage, débordement et accessibilité (`utilities/display.less`)

* **Affichage statique** : `.block`, `.inline`, `.inline-block`, `.flex`, `.inline-flex`, `.grid`, `.inline-grid`, `.contents`, `.flow-root`, `.hidden`.
* **Visibilité dans le flux** : `.visible`, `.invisible`.
* **Débordement** : `.overflow-hidden`, `.overflow-auto`, `.overflow-x-auto`, `.overflow-y-auto`.
* **Accessibilité** : `.sr-only` (masquage visuel accessible aux lecteurs d'écran).
