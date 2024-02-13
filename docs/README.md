# coeur-de-fer

`coeur-de-fer` is a tool written in [{less}](https://lesscss.org) intended to conceive **customized CSS Frameworks**. Its purpose is to help build easier and quicker CSS for front-end web design, with simple, extensive and extendable components to mix and use. It is intended to be used on **conception level**.

It's not assuming which component you will be using; on the contrary, this tool is about helping you **build the components you need**.

On a practical level, <code>coeur-de-fer</code> is a library of {less} **mixins** and **functions** aimed at framework creation. They handle common and precise CSS processing for **layout**, **paint** and **composite** stages of design.

##  Installation

Install `coeur-de-fer` source **{less}** files via `npm` or `git submodule`. The shipped package will be ready to be used directly on your project.

```bash
npm i @wizhou/coeur-de-fer
```

```bash
git submodule add https://github.com/wizhou/coeur-de-fer.git coeur-de-fer
```

## Quickstep

There is multiple way to install and use `cœur-de-fer`.

### Use it as a powertool in {less}

The more straightforward way to use `cœur-de-fer` is to use it to enhance your own **{less}** writing on your project. You'll need to import all the library to do it.

The easiest way to do it is by importing the library into your main **{less}** file before anything else.

``` less
@import (less) '{path-to-coeur-de-fer}/index.less';
```

`{path-to-coeur-de-fer}` is the path where `cœur-de-fer` is in your project.

If you use **npm** and a package manager like **Parcel**, you can use the shorthand:

``` less
@import (less) '@wizhou/coeur-de-fer/index.less';
```

You can also import the library inside a JS framework like [Vue.js](https://vuejs.org/) or [React](https://reactjs.org/) to be used on scoped CSS inside components.

``` js
import "@wizhou/coeur-de-fer/index.less";
```

Then you will have access to every mixins and functions to use directly in your own file. No, really, that's it. There is nothing more to import.

### Use a compiled version

If you only wish to use some basic rules and shorthand classes of `cœur-de-fer` without using mixins and functions or any **{less}** properties, you can link to the compiled version of the library into your **CSS** file :

``` css
@import '@wizhou/coeur-de-fer/dist/index.css';
```

## Prerequisites
`cœur-de-fer` is built upon **{less}**, which is a CSS preprocessor. Basically, `cœur-de-fer` is a library of **{less}** mixins and functions; thus, it’s necessary to use **{less}** in your project to work with `cœur-de-fer`.

Currently, `cœur-de-fer` is using the version [less @4.2.0](https://github.com/less/less.js/releases/tag/v4.2.0) of **{less}**.

You will need to use a **{less}** compiler in order to make valid CSS for your project. You can either install **{less}** from [their website](https://lesscss.org/), install a live compiler in the browser, or use a package manager like [Parcel](https://parceljs.org/) to bundle your code.

### Install {less}

You can use a package manager like [npm](https://www.npmjs.com/) or [Yarn](https://yarnpkg.com/) to install **{less}**/.
At the root of your project, type:

```bash
  npm i less -D
```

This will save **{less}** inside your `devDependencies`. You could also save it globally.

Then, when you need to compile your **{less}** code into usable CSS:

```bash
  lessc styles.less styles.css
```

`styles.less` is your working **{less}** file with `cœur-de-fer` imported into at the start of the file, `style.css` is the output file name.


### Use a compiler in the browser


First, link your stylesheet inside the `<head></head>` of your page :

``` html
<head>
  …
  <link rel="stylesheet/less" type="text/css" href="styles.less" />
  …
</head>
````

Then, link the script file before the end of the `<body></body>` of the page :

``` html
<body>
   …
  <script src="https://cdn.jsdelivr.net/npm/less" ></script>
</body>
```

### Use Parcel.js

If you use a build tool, you might already have a configuration that suits your needs. Otherwise, you'll need at minima to set Parcel to serve or build your **{less}** files with `cœur-de-fer` in it.

Firstly, install [Parcel](https://parceljs.org/) into your project

```bash
npm i parcel -D
```

This will save Parcel inside your `devDependencies`.

Then, assuming that you have imported `cœur-de-fer` inside a main less file like `styles.less`.

``` bash
parcel watch styles.less
```

This will create an `index.css` file and rebuild it on the fly while you are making changes.

When you have ended development and are ready to build your project.

``` bash
parcel build styles.less
```

This will perform a single production and exit. Allowing for production optimizations of your code, like CSS minifying.

To have a more in depth dive into the possibilites of Parcel, go to [their documentation](https://parceljs.org/docs/).

## Configuration <!-- {docsify-ignore} -->
Now that you have successfully installed and liked `cœur-de-fer` to your project, you can configure it to suite your need. By creating your own [config.less](configuration.md) file.


