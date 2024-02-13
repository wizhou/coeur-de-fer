# The logic of `cœur-de-fer`

So, what is `cœur-de-fer`? How it is built? And what can you do with it?

The idea is to help build faster websites with a lot of redundant styling pre-handled by the library, and to be more precise with graphic design and type handling on the fly. Also, to give a base layer upon which to build your project, like an underpaint for a portrait, to **help your design choices to be smooth and to look evenly**.

Furthermore, instead of attempting to create yet another CSS architecture, the aim is to bring visual design fundamentals to the front light and to deal with its keys elements: *alignment, spacing, typography, type pairing, consistency, sizing and color*. In the end, `cœur-de-fer` **is a tool made by a web designer to help himself create more consistent and clean websites**.

`Cœur-de-fer` is made to avoid the multiplication of slightly different font sizes, line heights, or letter spacing. It gives a name to these elements and leads to a more polished and consistent design.

It is prescriptive on some levels. It point to a way of creating layouts; of naming composents and modules; of creating the visual identity of your website.

---

For all of this, `cœur-de-fer` works in four different spheres, that are complementary:

1. Layout and the shell of the website
2. Visual identity, type and graphic design, content
3. Components building
4. Shorthands, functions and mixins.

## Layout design

Think of the layout level as the main zones that create the skeleton of the website. They are the HTML5 section related elements, like `<header>`, `<section>`, `<aside>`, `<main>`… As well as any element that can give structure to the site. These elements are deeply rooted within the **zoning** of the site.

<img alt="Diagram about shell and zones" src="_media/shell.png" width="400px" style="margin: 2rem auto; display: block;">

### Zoning

The **zoning** is the creation of different **zones** inside the website. Each **zone** has a meaning, is relevant *storywise* in the project, only has a functional aspect, serves as an advertisement, etc.
E.g., the **header** is a zone, a **banner** with an ad is a zone, a **section** with the dishes of the day within a restaurant site is a zone, and a **table** giving the compatibility of a vacuum cleaner replacement part is a zone.

Website are built packing theses different zones in one layout and giving them a meaning within the context of the site.

### Shell
At a lever higher, the layout of the website is composed by the **shell**. To give it simply, the shell is all the styles than can be loaded to make the website work, without any content, modules or components.

They are the snail's **shell**, where the content would be the slug.

<img alt="Diagram of a snail" src="_media/snail.png" width="400px" style="margin: 2rem auto; display: block;">


While the layout has a meaning within the **pellicular storytelling** of a website, the shell is the **functionnal pendant** of it. It is focused on :
- Where the styles are writen?
- On what level does it apply?
- Where are they shipped ?

On the layout level, `coeur-de-fer` is prescriptive. Meaning that it is making choices about how the differents layout layers and containers should behave and structure the project. It is also giving names to main layout classes.

Simple as it is, this system suffice to build a basic website, but its main intent is to be extended as needed for the project at hand.


### Quickstart

There is two ways of using the layout level. Either give the class `.layout` to the root element of the project. Or, use the mixin class `.layout()` inside this same root element. This root element can be the `<body>` or a container `.app` div. This root element will contain the base layout of the site, like `<header>`, `<footer>`, etc.

This root element will be the outer shell of the project. The shell is like the skeleton of the website. It contains the core components, but does not contain any data. The class present in the shell are at root and are always visible.

For example, let assume the project use the following scenario. The root container is a `<div>` with the `.layout` class.

```html
<html>
  <body class="layout">
    <header class="header">…</header>
    <main class="main">
      <section class="section">
        …
      </section>
    </main>
    <aside class="promo">…</aside>
    <footer class="footer">…</footer>
  </body>
</html>
```


Learn more about layout in the dedicaded page : [layout](layout.md).

## Content design

## Components design

## Functions and mixins
