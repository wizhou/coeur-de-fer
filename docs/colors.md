# Colors

There are two ways of working with colors in `cœur-de-fer`. The colors that are **variable** and the colors that are **static**. You can also change colors with tints and use color functions in your project.

## Variable colors

Every project has its own identity and unique sets of colors. These colors are thought as variables, because *they will change with every project*.

In `cœur-de-fer`, you can define these colors inside a map of value `@palette`. Write them inside the config file.

``` less
@palette: {
  @first: red;
  @second: blue;
  @third-green: green;
  …
}
```

For ease of use, all colors names are written in **kebab case**.

Then, cœur-de-fer will create the following classes based on the color defined in the `@palette` map.

``` css
.palette-color-first {
  color: red;
}

.palette-background-color-first {
  background-color: red;
}

.palette-border-color-first {
  border-color: red;
}

.palette-outline-color-first {
  outline-color: red;
}
```

?> You can also directly call your color with the lookup syntax `@palette[first]`.

``` less
.snail-class {
  background-color: @palette[@first];
}
```

Will output

``` css
.snail-class {
  background-color: red;
}
```

!> Note that you cannot directly link the generated classes inside your less file :

``` less
.snail-class {
  .palette-background-color-first(); // Will not work
}
```

## Static colors

The static colors are a set of elementary colors that are continuous. Think of the color of a rule line `<hr>`. Else, these are the basic colors used to make the `coeur-de-fer` work by default. Like the primary color for a button.

These colors are defined inside the map `@colors`.

``` less
@colors: {
  @primary: red;
  @secondary: blue;
  @text: black;
  @border: gray;
  @background: white;
  @success: green;
  @danger: pink;
  @warning: yellow;
  @info: turquoise;
}
```

!> You can change the value of the colors defined inside the `@colors` map, but **you cannot delete** any of these colors.


## Tints

Multiple tints allows to play with colors and to change how they appears.

``` less

@tints: {
  // Saturation
  @tonic: saturate 10% relative;
  @ultratonic: saturate 20% relative;

  // Darkening
  @dark: darken 80% relative;
  @gloom: darken 60% relative;
  @dusk: darken 40% relative;

  // Lightening
  @major: tint 2%;
  @mediant: lighten 20%;
  @sensible: lighten 25%;
  @minor: lighten 30%;
  @brittle: lighten 40%;
}
```

### Built-in classes

For every colors inside the two maps `@palette` and `@colors`, helpers classes are generated to be used inside your template.

These classes are built this way:

``` less
.{map name}-{css property name}-{map color name}-{tint name}
```

So, the following pair `@colors[@primary]` and `@tints[@dusk]` will generate the following :

``` css
.colors-background-color-primary-dusk {
  color: #990000;
}

.colors-border-color-primary-dusk {
  color: #990000;
}

.colors-color-primary-dusk {
  color: #990000;
}

.colors-outline-color-primary-dusk {
  outline-color: #990000;
}
```

### Caller function

You can also call for a specific color / tint pair to use with the following mixin:

``` less
color: .get-color(@colors[@primary], @tint[@dusk])[];
```

Will output:

``` css
color: #990000;
```

## Color functions & operation

?> Work in progress
