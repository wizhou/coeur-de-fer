# Formulaires et tableaux (`components/forms.less`, `components/tables.less`)

Les **formulaires** et les **tableaux** sont isolés dans le module `components/` afin de garder la typographie légère et de permettre leur activation indépendante via `config/forms.less` et `config/tables.less`.

---

## 1. Formulaires

### Fichiers et configuration (`config/forms.less`)

* **`config/forms.less`** : `@forms-options` (`base: true`) et `@forms` (`border-color`, `focus-color`, `radius`).
* **`functions/forms.less`** : mixin `.range(...)` pour personnaliser `input[type=range]` sur tous les navigateurs.
* **`components/forms.less`** : classes `.form-group`, `.form-element`, `.form-check`, `.form-check-input` et styles de `label`.

### Classes disponibles

* **`.form-group`** : conteneur vertical espacé par `@typography[base-margin]`.
* **`.form-element`** : champ pleine largeur (`width: 100%`), bordure neutre, transitions douces et anneau de focus accessible sur `:focus-visible` / `.is-focus`.
* **`.form-check` & `.form-check-input`** : alignement propre pour cases à cocher (`checkbox`) et boutons radio (`radio`).

```html
<div class="form-group">
  <label for="email">Adresse e-mail</label>
  <input id="email" type="email" class="form-element" />
</div>

<div class="form-check">
  <input id="optin" type="checkbox" class="form-check-input" />
  <label for="optin">Recevoir les actualités</label>
</div>
```

---

## 2. Tableaux

### Fichiers et configuration (`config/tables.less`)

* **`config/tables.less`** : `@tables-options` (`base: true`) et `@tables` (`margin`, `cell-padding-y`, `cell-padding-x`, `border-color`).
* **`components/tables.less`** : styles pour `table` et `.table`, ainsi que les variantes `.table-compact` et `.table-borderless`.

```html
<div class="overflow-x-auto">
  <table class="table table-compact">
    <thead>
      <tr>
        <th>Nom</th>
        <th>Valeur</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Max width</td>
        <td>960px</td>
      </tr>
    </tbody>
  </table>
</div>
```
