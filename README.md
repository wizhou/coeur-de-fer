# Cœur-de-fer

**Cœur-de-fer** est une bibliothèque écrite en [{less}](https://lesscss.org) conçue pour accélérer la création d'architectures CSS sur mesure lors de la conception de sites web.

Pensée par un web designer pour son propre flux de travail, elle agit comme une **sous-couche structurelle et typographique** : elle harmonise les espacements, les échelles de titres, la grille et les composants essentiels tout en restant légère, modulaire, **desktop-first** et **opt-in**.

---

## Philosophie

* **Sous-couche neutre par défaut** : Cœur-de-fer n'impose ni esthétique lourde ni palette rigide. Les composants reposent sur `currentColor` et `inherit`, tandis qu'un thème optionnel (`theme/theme.less`) fournit une base sobre si nécessaire.
* **Cohérence typographique et spatiale** : éviter la multiplication d'interlignes, de marges ou de tailles de police arbitraires grâce à une échelle modulaire et des repères nommés.
* **Contrôle granulaire (opt-in)** : chaque module possède sa carte d'options (`*-options`) permettant d'activer ou de désactiver exactement ce dont le projet a besoin.
* **Approche desktop-first** : les règles de base s'écrivent pour l'écran large et s'adaptent vers le bas via la carte `@media` (`tablet`, `mobile`).

---

## Installation

### Via npm

```bash
npm i @wizhou/coeur-de-fer
```

### Via Git Submodule

```bash
git submodule add https://github.com/wizhou/coeur-de-fer.git coeur-de-fer
```

### Prérequis et compilation

Cœur-de-fer s'appuie sur **LESS** (version 4.2.0 ou supérieure). Vous pouvez le compiler avec `lessc` ou un bundler comme **Parcel** :

```bash
npm i less -D
npx lessc styles.less styles.css
```

---

## Démarrage rapide

Importez `index.less` au début de votre feuille principale, puis surchargez les paramètres souhaités :

```less
@import (less) '@wizhou/coeur-de-fer/index.less';

// Exemple de personnalisation
@layout[max-width]: 1140px;
@typography[base-type-ratio]: @type-ratios[majorThird];
@responsive-options[display]: true;
```

### Structure HTML de base (la coquille `.layout`)

```html
<!DOCTYPE html>
<html lang="fr">
  <body class="layout">
    <header class="section">
      <div class="flow aperture">…</div>
    </header>

    <main class="section">
      <div class="flow aperture">
        <div class="row">
          <div class="col-8 mobile-col-12">Contenu principal</div>
          <aside class="col-4 mobile-col-12">Colonne latérale</aside>
        </div>
      </div>
    </main>

    <footer class="section">
      <div class="flow aperture">…</div>
    </footer>
  </body>
</html>
```

---

## Architecture du projet

L'ordre d'import dans `index.less` suit 11 couches strictes :

1. **`config/`** : cartes de configuration et drapeaux d'activation (`*-options`). Ne génère aucun CSS.
2. **`functions/`** : mixins et helpers de calcul (`.color-scale`, `.scale-type`, `.generate-columns`, `.generate-grid-*`, `.flex-*`, `.button-theme`, `.build-shadow`, `.range`, filtres, transformations, bordures/dégradés). Ne génère aucun CSS.
3. **`reset/`** : remise à zéro HTML5, médias fluides et `:focus-visible` accessible.
4. **`layout/`** : coquille (`.layout`, `.flow`, `.aperture`, `.section`, `.row`), grille de colonnes Flexbox (`.col-*`), système CSS Grid (`.grid`, `.grid-col-*`, `.grid-auto-fit`, `.grid-span-*`) et classes Flexbox.
5. **`typography/`** : échelle modulaire, titres (`h1` au sommet), paragraphes, listes et citations.
6. **`components/`** : boutons (`.button`), médias (`.figure`), superpositions (`.shadow`, `.tooltip`, `.paper`), formulaires (`.form-*`) et tableaux (`.table`).
7. **`composite/`** : animation `@keyframes rotate360` et utilitaires de filtres/transformations.
8. **`boxes/`** : utilitaires d'arrondis par coin/côté et dégradés.
9. **`utilities/`** : utilitaires d'espacement (`.m-*`, `.p-*`, `.gap-*`), d'affichage statique (`.block`, `.flex`, `.grid`, `.hidden`), de débordement (`.overflow-*`) et d'accessibilité (`.sr-only`).
10. **`responsive/`** : bascules d'affichage par point de rupture (`.block-tablet`, `.flex-mobile`, etc.) et visibilité conditionnelle (`.show-*`, `.hide-*`).
11. **`theme/`** : thème global optionnel (`theme/theme.less`), désactivé par défaut dans `index.less`.

---

## Documentation détaillée

* [Layout et grille (Flexbox & CSS Grid)](docs/layout.md)
* [Typographie](docs/typography.md)
* [Couleur et thème](docs/couleur.md)
* [Formulaires et tableaux](docs/formulaires-tableaux.md)
* [Composants (boutons, figures, superpositions)](docs/composants.md)
* [Composite (animations, filtres et transformations)](docs/composite.md)
* [Boxes (arrondis et dégradés)](docs/boxes.md)
* [Utilitaires (espacement et affichage)](docs/utilities.md)
* [Responsive (visibilité et bascules d'affichage)](docs/responsive.md)