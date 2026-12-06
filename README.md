# Fridge Binge Palette

> A 52-color palette built in **2015** for the games of FridgeBinge, shown as a single page where each color reveals its hex code on hover.

**Live:** https://2015-palette-xaviro.netlify.app

## About

The color system behind my FridgeBinge mini-games (see [CarCrash](https://github.com/xrochoa/2016-carcrash-xaviro)). Twelve hues across the spectrum, each in four shades (light, primary, dark and darker), plus a four-step gray scale. Hover over any swatch to read its hex code.

## Tech Stack

| Layer | Tool |
|-------|------|
| Rendering | AngularJS 1.4 (`ng-repeat`) |
| Layout | Bootstrap 3 grid |
| Hosting | Netlify, deployed from this repo on every push |

There is no build step: the site is the `src/` folder as it is.

## Run locally

```
npm start
```
