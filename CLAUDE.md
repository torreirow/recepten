# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Hugo static site for the Toorrenaer family recipe collection, built using the Summer QRemix theme. The site is primarily in Dutch and contains recipes with structured metadata, ingredients, instructions, and images.

## Commands

### Development Server
```bash
hugo server
```
Start the local development server. The site will be available at http://localhost:1313 with live reload enabled.

### Build
```bash
hugo
```
Build the static site. Output is generated in the `public/` directory.

### Clean Build
```bash
rm -rf public && hugo
```
Remove previous build artifacts and create a fresh build.

## Content Structure

### Recipe Organization
- All recipes are located in `content/recipe/<recipe_name>/index.md`
- Each recipe directory follows the structure:
  ```
  content/recipe/<recipe_name>/
  ├── index.md          # Recipe content and metadata
  └── images/           # Recipe images
      └── *.png|*.jpg
  ```

### Recipe Front Matter Format
Each recipe `index.md` file contains YAML front matter with the following structure:
```yaml
---
title: Recipe Title
ref: unique_recipe_reference
image: true
category: recept
time: 10 min
quantity: 2
tags:
  - tag1
  - tag2
ingredients:
  - name: Ingredient name
    unit: gram|tbsp|tsp|pince
    amount: '280'
side_image: ./images/filename.png
---
```

The body content follows the front matter and typically includes preparation instructions, notes, and cooking steps in Dutch.

## Theme Configuration

The site uses the `summer-qremix` theme (a Hugo port of the Jekyll Summer theme). Theme customization is done through `config.yaml`:
- Site title, tagline, and copyright
- Color scheme and font selection
- Header and logo images
- Navigation links

## Quiqr Integration

This site can be managed through Quiqr Desktop, a Hugo CMS. Quiqr configuration is stored in `quiqr/model/` with YAML files defining the content model and collections.

## Key Files

- `config.yaml` - Site configuration (base URL, theme, parameters)
- `content/_index.md` - Homepage content
- `content/page/about/index.md` - About page
- `themes/summer-qremix/` - Theme directory (should generally not be modified directly)

## Hugo Version

This site requires Hugo Extended. The project was originally built with v0.101.0 but works with newer versions.
