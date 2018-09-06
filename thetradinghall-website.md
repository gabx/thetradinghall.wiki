
<!-- TOC -->

- [General](#general)
- [Design](#design)
    - [CSS](#css)
    - [BEM](#bem)
        - [naming convention](#naming-convention)
        - [Block](#block)
        - [Element](#element)
        - [Modifier](#modifier)
    - [Material Design](#material-design)
        - [Colors](#colors)
    - [Footer](#footer)
    - [Design layout](#design-layout)
        - [Mobile first](#mobile-first)
        - [Content first](#content-first)
        - [Nav Bar](#nav-bar)
        - [Grid system](#grid-system)
        - [Inline-blocks](#inline-blocks)
        - [Server side includes](#server-side-includes)
        - [Fonts](#fonts)
            - [Bitter font](#bitter-font)
- [Hugo](#hugo)
    - [Install](#install)
    - [Project organization](#project-organization)
    - [Configuration](#configuration)
        - [Pertty URL](#pertty-url)
    - [Markdown](#markdown)
        - [Tweak the site](#tweak-the-site)
    - [Basic commands](#basic-commands)
        - [Deploy website](#deploy-website)
        - [Dev vs Prod](#dev-vs-prod)
            - [Dev](#dev)
            - [Prod](#prod)
    - [Directory structure](#directory-structure)
        - [archetypes](#archetypes)
            - [Custom archetypes](#custom-archetypes)
            - [Basic front matter](#basic-front-matter)
    - [Organization of content](#organization-of-content)
        - [Sections](#sections)
        - [Content type](#content-type)
            - [Define a content type](#define-a-content-type)
            - [Create a Type Layout Directory](#create-a-type-layout-directory)
        - [Index](#index)
        - [Paths](#paths)
    - [Templates](#templates)
        - [Basics](#basics)
        - [Variables](#variables)
        - [Includes](#includes)
        - [Partial](#partial)
        - [Iteration](#iteration)
        - [Conditionals](#conditionals)
        - [Context](#context)
            - [Global Context](#global-context)
        - [Whitespace](#whitespace)
        - [Comments](#comments)
    - [Base templates and blocks](#base-templates-and-blocks)
        - [Look up order](#look-up-order)
            - [Example](#example)
        - [Define base template](#define-base-template)
            - [Override the Base Template](#override-the-base-template)
    - [Theme](#theme)
        - [Use theme](#use-theme)
            - [Based on](#based-on)
    - [Post](#post)
    - [Hosting and deployement](#hosting-and-deployement)
        - [Netlify](#netlify)
- [Jamstack](#jamstack)
    - [Technologies](#technologies)
- [Chroma](#chroma)
    - [Quick start](#quick-start)
- [ImageOptim](#imageoptim)
- [Nodejs](#nodejs)
    - [Package manager](#package-manager)
        - [Usage](#usage)
- [Caddy server](#caddy-server)
- [Google analytics](#google-analytics)
- [Google Webmaster](#google-webmaster)
    - [SEO](#seo)
- [Gooogle tag manager](#gooogle-tag-manager)
- [Progressive web app](#progressive-web-app)
- [Forestry](#forestry)
- [Licence](#licence)
    - [Common creative](#common-creative)
    - [SPDX](#spdx)
- [Resources](#resources)

<!-- /TOC -->

# General

All materials are gathered in `/sysroot/home/development/`


# Design

## CSS

CSS3:
http://www.w3schools.com/w3css/default.asp

## BEM

[BEM](https://en.bem.info/methodology/), Block Element Modifier, is a methodology to develop sites which should be launched fast and supported for a long time. It helps to create extendable and reusable interface components.

```C
.block {}
.block__element {}
.block__element_modifier {}
```
Blocks, elements, and modifiers are all called BEM entities.
Blocks can be implemented in one or more technologies, for example:

- behavior — JavaScript, CoffeeScript
- appearance — CSS, Stylus, Sass
- templates — BEMHTML, BH, Jade, Handlebars, XSL
- documentation — Markdown, Wiki, XML.

### naming convention

The main idea of the naming convention is to make names of CSS selectors as informative and clear as possible. This will help make code development and debugging easier and also solve some of the problems faced by web developers


- block-name__elem-name : An element name is delimited by a double underscore
- owner-name_mod-name_mod-val: A modifier name is delimited by a single underscore

### Block

A logically and functionally independent page component, the equivalent of a component in Web Components. A block encapsulates behavior (JavaScript), templates, styles (CSS), and other implementation technologies.

Blocks can be nested inside any other blocks.
Blocks can be moved around on a page, moved between pages or projects. The implementation of blocks as independent entities makes it possible to change their position on the page and ensures their proper functioning and appearance


### Element

A constituent part of a block that can't be used outside of it.


### Modifier

A BEM entity that defines the appearance and behavior of a block or an element.



NAMING CONVENTION
methodology overview css
Working with BEM entities requires a knowledge of their naming rules.




## Material Design



### Colors


Ghost white: #f8f8f8; 	rgb(248, 248, 255)

Blue: rgb(60, 76, 119) rgb(77, 97, 153)

Grey #4C5670 rgb(76,86,112)

slate red: #670133 TTH red : #96031c (150,3,28) TTH_dark_red #7e0116 rgb(126, 1, 22)

blue letter : #90B3E3

vert: #29417


## Footer

stick to bottom
http://www.cssstickyfooter.com/using-sticky-footer-code.html

## Design layout

### Mobile first

Starts with the small-screen styles and layers on the styles for larger widths, rather than beginning with larger-width styles and nullifying them for smaller screens.

### Content first

“content first, navigation second.”

It’s my belief that in order to embrace designing native layouts for the web – whatever the device – we need to shed the notion that we create layouts from a canvas in. We need to flip it on its head, and create layouts from the content out.
it should be the content that dictates the media queries.

### Nav Bar

Vertical Navigation Bar. Options:
Always display the [navigation pane](http://www.w3schools.com/w3css/w3css_sidenav.asp) to the left of the page content.
Use a collapsible, "fully automatic" responsive side navigation.
Shift the page content to the right, when opening the navigation pane.


Animated Sidenav Example

W3.CSS provide the following animation classes:



### Grid system

In grid layout, the content of a grid container is laid out by positioning and aligning it into a grid. The grid is an intersecting set of horizontal and vertical grid lines that divides the grid container’s space into grid areas, into which grid items (representing the grid container’s content) can be placed. There are two sets of grid lines: one set defining columns that run along the block axis (the column axis), and an orthogonal set defining rows along the inline axis (the row axis). [CSS3-WRITING-MODES]


[css grids](https://drafts.csswg.org/css-grid/)

The capabilities of grid layout address these problems. It provides a mechanism for authors to divide available space for layout into columns and rows using a set of predictable sizing behaviors. Authors can then precisely position and size the building block elements of their application into grid areas defined by the intersection of these columns and rows.  By combining grid layout with media queries, rearrange the layout of elements independent of their source order, to achieve the desired layout in both orientations


[Unsemantic](http://unsemantic.com/) is a fluid grid system that is the successor to the 960 Grid System. It works in a similar way, but instead of being a set number of columns, it's entirely based on percentages.

[Fluid grid](http://alistapart.com/article/fluidgrids)


### Inline-blocks

inline-block [(better than using floats)](http://joshnh.com/weblog/why-you-should-use-inline-block-when-positioning-elements/).
Floats were originally used for wrapping text, and as such, they can play up when used to align elements. The most well-known issue is that non floated elements don’t recognise floated children. This is due to floated elements being removed from the normal flow of the document.


With [inline-block](http://www.w3schools.com/css/css_inline-block.asp), you can create a grid of boxes that fills the browser width and wraps nicely. This has been possible for a long time using float , but now with inline-block it's even easier. inline-block elements are like inline elements but they can have a width and height.
It has been possible for a long time to create a grid of boxes that fills the browser width and wraps nicely (when the browser is resized), by using the float property.

However, the inline-block value of the display property makes this even easier.

inline-block elements are like inline elements but they can have a width and a height.

When using Responsive Grids, you can control how the grid behaves at specific breakpoints by adding class names. Pure's default responsive grids comes with the following class names and media query breakpoints.


### Server side includes

SSI (Server Side Includes) are directives that are placed in HTML pages, and evaluated on the server while the pages are being served. They let you add dynamically generated content to an existing HTML page, without having to serve the entire page via a CGI program, or other dynamic technology.



### Fonts


#### Bitter font

Bitter: Motivated by my love for the pixel I designed Bitter. A "contemporary" slab serif typeface for text, it is specially designed for comfortably reading on any computer or device. The robust design started from the austerity of the pixel grid, based on rational rather than emotional principles. It combines the large x-heights and legibility of the humanistic tradition with subtle characteristics in the characters that inject a certain rhythm to flowing texts.


# Hugo

[Hugo](https://gohugo.io/) is a popular open-source static site generators written in [Golang](https://golang.org/).


## Install

There is a rpmpackage for Fedora to  install from CLI.

## Project organization

 Hugo’s CLI scaffolds a [project directory](https://gohugo.io/getting-started/directory-structure/) structure and then takes that single directory and uses it as the input to create a complete website. Running the `hugo new site` generator from the command line will create a directory structure with the following elements:

```TEXT
├── archetypes
├── config.toml
├── content
├── data
├── layouts
├── static
└── themes
```


- **archetypes**: here we define what our content is, we can set default tags or categories and define types such as a post, tutorial or product here
- **config.toml**: main configuration is in here, we can define all of the websites title, language, urls etc here
- **content**: the content pages of the site are stored here, sub directories are used for sections to help organize the content, create a content/products for your products content for example
- **data**: Site data such a localization configurations go here
- **layouts**: layouts for the Go html/template library which Hugo utilizes go here
- **static**: Any static files here will be compiled into the final website, total freedom is allowed so you can serve any css,js or image file for example.
- **themes**: Create new themes or clone themes from github into this directory to use them with your site. 


Copy the theme in `themes/` directory.

## Configuration

Everything is gathered in `/var/home/development/hugo` and the configuration file is  `/var/home/gabx/.config/hugo/config.toml`. An _alias_ to `hugo` command has been created to take into account the file emplacement.

The user can choose to override that default with one or more site config files using the command line `--config` switch.

Config file example, `config.toml`:

```C
baseURL = "https://yoursite.example.com/"
footnoteReturnLinkContents = "↩"
title = "My Hugo Site"

[params]
  AuthorName = "Jon Doe"
  GitHubUser = "spf13"
  ListOfFoo = ["foo1", "foo2"]
  SidebarRecentLimit = 5
  Subtitle = "Hugo is Absurdly Fast!"

[permalinks]
  post = "/:year/:month/:title/"
```

_**NOTE**_: we use the [TOML](https://github.com/toml-lang/toml) language to write the configuration file, but Hugo accept `.json` and `.yaml`.

### Pertty URL

Hugo use [pretty url](https://gohugo.io/content-management/urls/#pretty-urls).

Example:

```C
content/posts/_index.md
=> example.com/posts/index.html
content/posts/post-1.md
=> example.com/posts/post-1/
```

## Markdown

Hugo uses [blackfriday](https://github.com/russross/blackfriday) markdown processor.

### Tweak the site

This is done with editing the `config.toml` file.

## Basic commands

* `% hugo help` displays all basic commands
* `% hugo` renders your site into `public/` dir and is ready to be deployed to your web server
* `% hugo server -t MyTheme -w -D` run a fully functioning web server while simultaneously watching your file system for additions, deletions, or changes.
To use directly the command in production, add `disableLiveReload = true` in config file, or run `hugo server --watch=false`.

### Deploy website

After running `hugo server` for local web development, you need to do a final `hugo` run without the server part of the command to rebuild your site. You may then deploy your site by copying the `public/` directory to your production web server.

### Dev vs Prod
#### Dev

To start a server that builds draft content, specify a different directory: `% hugo server -wDs hugo/docs -d dev`

`-d` is for destination, `-w` for watch for changes, `-s` forsource, `-D` for includent content marked as draft.

#### Prod

When the content is ready for publishing, use the default `public/` dir:
`% hugo -s hugo/docs`


## Directory structure
### archetypes

When running `hugo new`, Hugo create new content files with `date`,`title` and `draft=true`. You can create your own [archetypes](https://gohugo.io/content-management/archetypes/) with custom preconfigured front matter fields as well.

Running `hugo new posts/myPost.md` will create a new content file in `content/posts/myPost.md` using the first archetype filefound in this order:

1. `archetypes/posts.md`
2. `archetypes/default.md`
3. `themes/my-theme/archtypes/posts.md,default.md`

#### Custom archetypes

You can create as many archetypes as you want. When you run `hugo new`, just specifie the archetype this way:

`% hugo new MyArchetype/MyPost.md`



 ### Front matter

Now edit the file in `content/post/MyPost.md`, it will contain something similar to the following by default:

```txt	
+++
date = "2016-09-26T13:19:03+07:00"
title = "first post"
draft = true
+++
```

The content inside `+++` is the **TOML** configuration for the post. This configuration is called [**front matter**](https://gohugo.io/content-management/front-matter/). It enables you to define post configuration along with its content. By default, each post will have the configuration properties shown above.

#### Basic front matter

the layout Hugo should select from the lookup order when rendering the content. If a type is not specified in the front matter, Hugo will look for the layout of the same name in the layout directory that corresponds with a content’s section. See “Defining a Content Type”
 
## Organization of content

Without any additional configuration, the following will just work:

```C
└── content
    └── about
    |   └── _index.md  // <- https://example.com/about/
    ├── post
    |   ├── firstpost.md   // <- https://example.com/post/firstpost/
    |   ├── happy
    |   |   └── ness.md  // <- https://example.com/post/happy/ness/
    |   └── secondpost.md  // <- https://example.com/post/secondpost/
    └── quote
        ├── first.md       // <- https://example.com/quote/first/
        └── second.md      // <- https://example.com
```

### Sections

A [Section](https://gohugo.io/content-management/sections/) is a collection of pages that gets defined based on the organization structure under the `content/` directory. By default, all the **first-level** directories under `content/` form their own sections (**root** sections). If a user needs to define a section `foo` at a deeper level, they need to create a directory named `foo` with an `_index.md` file 

Example:
```txt
content
└── blog        <-- Section, because first-level dir under content/
    ├── funny-cats
    │   ├── mypost.md
    │   └── kittens         <-- Section, because contains _index.md
    │       └── _index.md
    └── tech                <-- Section, because contains _index.md
        └── _index.md
```

### Content type

Hugo supports sites with multiple content types and assumes your site will be organized into sections, where each section represents the corresponding type. 

Hugo assumes that your site will be organized into sections and each section represents a corresponding type. This is to reduce the amount of configuration necessary for new Hugo projects.

If you are taking advantage of this default behavior, each new piece of content you place into a section will automatically inherit the type. Therefore a new file created at `content/posts/new-post.md` will automatically be assigned the type posts. Alternatively, you can set the content type in a content file’s front matter in the field “`type`”.

#### Define a content type

The following examples take you stepwise through creating a new type layout for a content file that contains the following front matter:

`content/events/my-first-event.md`

```txt
+++
title = My First Event
date = "2016-06-24T19:20:04-07:00"
description = "Today is my 36th birthday. How time flies."
type = "event"
layout = "birthday"
+++
```

_**NOTE**_ : 
By default, Hugo assumes `*.md` under `events` is of the `events` content type.  If you do not specifically declare content types in your front matter or develop specific layouts for content types, Hugo is smart enough to assume the content type from the file path and section.

#### Create a Type Layout Directory 

Create a directory with the name of the type in `/layouts`. For creating these custom layouts, **type is always singular**; e.g., `events` => `event` and `posts` => `post`.

### Index

`_index.md`

### Paths


## Templates

[Go templates](https://gohugo.io/templates/introduction/) provide an extremely simple template language that adheres to the belief that only the most basic of logic belongs in the template or view layer. Go templates are HTML files with the addition of variables and functions. Go template variables and functions are accessible within `{{ }}`.

### Basics

- variable : `{{ foo }}`
- function: `{{ add 1 2 }}`.  Parameters are separated by space.
- methods and fields: `{{ .Params.bar }}` . Access the bar parameterof a page.
- parentheses are used for groups: `{{ if or (isset .Params "alt") (isset .Params "caption") }} Caption {{ end }}`


### Variables

This is how you access a `Page` [variable](https://gohugo.io/variables/) from a template:
```HTML
<title>{{ .Title }}</title>
```

### Includes

When including another template, you will need to pass it the data that it would need to access. The templates location will always be starting at the `layouts/` directory within Hugo.

_**NOTE**_: 
to pass along the current context, please remember to include a trailing dot.

### Partial

The partial function is used to include partial templates using the syntax `{{ partial "<PATH>/<PARTIAL>.<EXTENSION>" . }}`.

Example:
```HTML
{{ partial "header.html" . }}
```

### Iteration

Hugo use the `range` function
```HTML
{{range $index, $element := array}}
   {{ $index }}
   {{ $element }}
{{ end }}
```

### Conditionals

`if`, `else`, `with`, `or`, and `and` provide the framework for handling conditional logic in Go Templates. Like range, each statement is closed with an `{{end}}`.

### Context

The most easily overlooked concept to understand about Go templates is that `{{ . }}` always refers to the current context. In the top level of your template, this will be the data set made available to it. Inside of an iteration, however, it will have the value of the current item in the loop; i.e., `{{ . }}` will no longer refer to the data available to the entire page. 

Example of variable independent of context:
```HTML
{{ $title := .Site.Title }}
<ul>
{{ range .Params.tags }}
    <li>
        <a href="/tags/{{ . | urlize }}">{{ . }}</a>
        - {{ $title }}
    </li>
{{ end }}
</ul>
```
#### Global Context 

`$` has special significance in your templates. `$` is set to the starting value of `.` (“the dot”) by default.
This means you have access to the global context from anywhere. Here is an equivalent example of the preceding code block but now using `$` to grab `.Site.Title` from the global context:

```HTML
<ul>
{{ range .Params.tags }}
  <li>
    <a href="/tags/{{ . | urlize }}">{{ . }}</a>
            - {{ $.Site.Title }}
  </li>
{{ end }}
</ul>
```

### Whitespace

Go 1.6 includes the ability to trim the whitespace from either side of a Go tag by including a hyphen `(-)` and space immediately beside the corresponding `{{` or `}}` delimiter.

For instance, the following Go template will include the newlines and horizontal tab in its HTML output:

```HTML
<div>
  {{ .Title }}
</div>
```
Which will output:
```HTML
<div>
  Hello, World!
</div>
```

Leveraging the `-` in the following example will remove the extra white space surrounding the `.Title` variable and remove the newline:

```HTML
<div>
  {{- .Title -}}
</div>
```
Which then outputs:
```HTML
<div>Hello, World!</div>
```

### Comments

Go templates support `{{/*` and `*/}}` to open and close a comment block. Nothing within that block will be rendered.

## Base templates and blocks

The base and block constructs allow you to define the outer shell of your master templates.

### Look up order

The lookup order for base templates is as follows:

    /layouts/section/<TYPE>-baseof.html
    /themes/<THEME>/layouts/section/<TYPE>-baseof.html
    /layouts/<TYPE>/baseof.html
    /themes/<THEME>/layouts/<TYPE>/baseof.html
    /layouts/section/baseof.html
    /themes/<THEME>/layouts/section/baseof.html
    /layouts/_default/<TYPE>-baseof.html
    /themes/<THEME>/layouts/_default/<TYPE>-baseof.html
    /layouts/_default/baseof.html
    /themes/<THEME>/layouts/_default/baseof.html

#### Example

As an example, let’s assume your site is using a theme called “mytheme” when rendering the section list for a post section. Hugo picks `layout/section/post.html` as the template for rendering the section. The `{{define}}` block in this template tells Hugo that the template is an extension of a base template.

Here is the lookup order for the post base template:

    /layouts/section/post-baseof.html
    /themes/mytheme/layouts/section/post-baseof.html
    /layouts/post/baseof.html
    /themes/mytheme/layouts/post/baseof.html
    /layouts/section/baseof.html
    /themes/mytheme/layouts/section/baseof.html
    /layouts/_default/post-baseof.html
    /themes/mytheme/layouts/_default/post-baseof.html
    /layouts/_default/baseof.html
    /themes/mytheme/layouts/_default/baseof.html


### Define base template

The following defines a simple base template at `_default/baseof.html`. As a default template, it is the shell from which all your pages will be rendered unless you specify another `*baseof.html` closer to the beginning of the lookup order.

`layouts/_default/baseof.html`

```HTML
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>{{ block "title" . }}
      <!-- Blocks may include default content. -->
      {{ .Site.Title }}
    {{ end }}</title>
  </head>
  <body>
    <!-- Code that all your templates share, like a header -->
    {{ block "main" . }}
      <!-- The part of the page that begins to differ between templates -->
    {{ end }}
    {{ block "footer" . }}
    <!-- More shared code, perhaps a footer but that can be overridden if need be in  -->
    {{ end }}
  </body>
</html>
```

#### Override the Base Template

From the above base template, you can define a default list template. The default list template will inherit all of the code defined above and can then implement its own "main" block from:

`layouts/_default/list.html`

```HTML
{{ define "main" }}
  <h1>Posts</h1>
  {{ range .Pages }}
    <article>
      <h2>{{ .Title }}</h2>
      {{ .Content }}
    </article>
  {{ end }}
{{ end }}
```
This replaces the contents of our (basically empty) “main” block with something useful for the list template. In this case, we didn’t define a "title" block, so the contents from our base template remain unchanged in lists.

## Theme

Hugo does not come with a default theme, so you must set one.
To create a new theme, run `hugo new theme MyTheme`.We have created a `tth` theme from scratch. To install a themefrom [Hugo gallery](https://themes.gohugo.io/):

```C
% cd themes
% git clone URL_TO_THEME
% rm -r THEME/.git
```

### Use theme

This can be done:

* via CLI, `hugo -t MyTheme` or `hugo server -t MyTheme`
* editing the configuration file: `theme: MyTheme`

#### Based on

TTH theme is based on [hyde](https://github.com/spf13/hyde), Port of [Mdo's](https://github.com/mdo) theme to Hugo. Hyde is a brazen two-column hugo theme based on the [Jekyll](http://jekyllrb.com/) theme of the same name. It pairs a prominent sidebar with uncomplicated content.

## Post

To create a new post, run `% hugo new posts/first-post.md`

The post consists of two sections. The first one is separated by +++. It contains metadata about your post, such as its title. In Hugo, this is called _front matter_. After the front matter, the article begins.

_**NOTE**_: its content is done whith editing the `hugo/themes/MyTheme/theme.toml` file.

```C
% cat content/posts/first-post.md
---
title: "First Post"
date: 2018-08-05T17:24:13+02:00
draft: true
keywords: []
description: ""
tags: []
categories: []
author: ""
---
```

## Hosting and deployement
### Netlify

[Netlify](https://gohugo.io/hosting-and-deployment/hosting-on-netlify/) can host your Hugo site with CDN, continuous deployment, 1-click HTTPS, an admin GUI, and its own CLI. 

https://gohugo.io/hosting-and-deployment/deployment-with-wercker/


https://github.com/mindok/hugodeploy

# Jamstack

[Jamstack](https://jamstack.org/) is a modern web development architecture based on client-side JavaScript, reusable APIs, and prebuilt Markup.Your project is built with the JAMstack if it meets three key criteria:
- Javascript: Any dynamic programming during the request/response cycle is handled by JavaScript, running entirely on the client. This could be any frontend framework, library, or even vanilla JavaScript.
- APIs: All server-side processes or database actions are abstracted into reusable APIs, accessed over HTTP with JavaScript. These can be custom-built or leverage third-party services.
- Markup: Templated markup should be prebuilt at deploy time, usually using a site generator for content sites, or a build tool for web apps.

TTH website will stick to Jamstack [best practices](https://jamstack.org/best-practices/)

## Technologies

- Hugo
- npm
- Google Analytics
- Netlify
- GitHub

# Chroma

[Chroma](https://github.com/alecthomas/chroma) is a general purpose syntax highlighter in pure Go. Chroma takes source code and other structured text and converts it into syntax highlighted HTML, ANSI-coloured text, etc.

## Quick start

A convenience function exists that can be used to simply format some source text, without any effort:

`err := quick.Highlight(os.Stdout, someSourceCode, "go", "html", "monokai")`

# ImageOptim

[ImageOptim](https://imageoptim.com/api) makes images load faster.


# Nodejs
## Package manager

[Yarn](https://yarnpkg.com/en/) package manager replace Bower.

First install repo on Fedora: `curl --silent --location https://dl.yarnpkg.com/rpm/yarn.repo | sudo tee /etc/yum.repos.d/yarn.repo`.

Install `nodejs` then `yarn`

### Usage

To start a project, cd project directory and then run `yarn init`. You will answer a few questions then a `package.json` fileis created with basic info.

- add package: `yarn add [package]` . This will create a directory called `node_modules` with packages inside.
- install/update all dependencies: `yarn install`

All commands can be found [here](https://yarnpkg.com/en/docs/cli/)

# Caddy server

[Caddy](https://caddyserver.com/) is the HTTP/2 web server with automatic HTTPS. 

# Google analytics

# Google Webmaster
## SEO

[Search Engine Optimization (SEO) Starter Guide](https://www.google.com/webmasters/#?modal_active=none)

Track your site's search performance with [Google Search Console](https://www.google.com/webmasters/tools)

# Gooogle tag manager

https://marketingplatform.google.com/about/tag-manager/

# Progressive web app

[Progressive web apps](https://developers.google.com/web/progressive-web-apps/) are experiences that combine the best of the web and the best of apps. They are useful to users from the very first visit in a browser tab, no install required. As the user progressively builds a relationship with the app over time, it becomes more and more powerful. It loads quickly, even on flaky networks, sends relevant push notifications, has an icon on the home screen, and loads as a top-level, full screen experience.

Follow [this Google tutorial](https://developers.google.com/web/fundamentals/codelabs/your-first-pwapp/) to create your first web app.

# Forestry
A static CMS that commits
https://forestry.io/#/


# Licence

## Common creative


## SPDX

The [SPDX License](https://spdx.org/licenses/) List is a list of commonly found licenses and exceptions used in free and open source and other collaborative software or documentation. The purpose of the SPDX License List is to enable easy and efficient identification of such licenses and exceptions in an SPDX document, in source files or elsewhere.

[Creative Commons Attribution Non Commercial 4.0 International](https://spdx.org/licenses/CC-BY-NC-4.0.html#licenseText) with short identifier **CC-BY-NC-4.0**






# Resources
- [Get BEM](http://getbem.com/introduction/)
- [MD tutorial](http://www.tutorialspoint.com/materialdesignlite/index.htm)
- [Best Googlefonts](https://jonassebastianohlsson.com/blog/2014/03/15/the-best-of-google-fonts-by-category/#serif-didone)
- [MD Off canvas menu](https://github.com/callmenick/Material-Menu)
- [960 grid system](http://sonspring.com/journal/960-grid-system)
- [Hugo website](https://gohugo.io)
- [Create website with Hugo](https://code.tutsplus.com/tutorials/make-creating-websites-fun-again-with-hugo-the-static-website-generator-written-in-go--cms-27319)
- [Giraffe academy](https://www.giraffeacademy.com/static-site-generators/hugo)
- [Hugo with Firebase](https://medium.freecodecamp.org/hugo-firebase-how-to-create-your-own-dynamic-website-for-free-in-minutes-463b4fb7bf5a)
- [Start a blog in 30 mn with Hugo](https://opensource.com/article/18/3/start-blog-30-minutes-hugo)
- [Hugo made Website github](https://github.com/Mokkapps/website)
- [Another github](https://github.com/ribice/kiss)
- [Up and running with Hugo](https://forestry.io/blog/up-and-running-with-hugo/)
- [Hugo Boilerplate](https://github.com/forestryio-templates/hugo-boilerplate)
- [Forestry](https://forestry.io/#/)
- [Hugo nuo theme](https://github.com/peterpuglisi/hugo-nuo)
