# HUGO

<!-- TOC -->

- [HUGO](#hugo)
    - [Install](#install)
    - [Project organization](#project-organization)
    - [Configuration](#configuration)
        - [Tweak the site](#tweak-the-site)
    - [Basic commands](#basic-commands)
        - [Deploy website](#deploy-website)
        - [Dev vs Prod](#dev-vs-prod)
            - [Dev](#dev)
            - [Prod](#prod)
        - [Directory structure](#directory-structure)
            - [archetypes](#archetypes)
            - [Config.toml](#configtoml)
    - [Theme](#theme)
        - [Use theme](#use-theme)
            - [Based on](#based-on)
    - [Post](#post)
    - [Resources](#resources)

<!-- /TOC -->

[Hugo](https://gohugo.io/) is a framework forbuilding websites. It is an open-source static site generator.

## Install

There is a rpmpackage for Fedora to  install from CLI.

## Project organization

 Hugo’s CLI scaffolds a [project directory](https://gohugo.io/getting-started/directory-structure/) structure and then takes that single directory and uses it as the input to create a complete website. Running the `hugo new site` generator from the command line will create a directory structure with the following elements:

```C
├── archetypes
├── config.toml
├── content
├── data
├── layouts
├── static
└── themes
```

Copy the theme in `themes/` directory.

## Configuration

Everything is gathered in `/var/home/development/hugo` and the configuration file is  `/var/home/gabx/.config/hugo/config.toml`. An _alias_ to `hugo` command has been created to take into account the file emplacement.

### Tweak the site

This is done with editing the `config.toml` file.

## Basic commands

* `% hugo help` displays all basic commands
* `% hugo` renders your site into `public/` dir and is ready to be deployed to your web server
* `% hugo server -D` run a fully functioning web server while simultaneously watching your file system for additions, deletions, or changes.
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




### Directory structure
#### archetypes

When running `hugo new`, Hugo create new content files with `date`,`title` and `draft=true`. You can create your own [archetypes](https://gohugo.io/content-management/archetypes/) with custom preconfigured front matter fields as well.

Running `hugo new posts/myPost.md`will create a new content file in `content/posts/myPost.md` using the first archetype filefound in this order:

1. `archetypes/posts.md`
2. `archetypes/default.md`
3. `themes/my-theme/archtypes/posts.md,default.md`

#### Config.toml

Mandatory.



## Theme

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









## Resources
- [Hugo website](https://gohugo.io)
- [A blog with Hugo](https://opensource.com/article/18/3/start-blog-30-minutes-hugo)
