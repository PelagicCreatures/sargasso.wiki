## Simple, Fast, Supervised Javascript Element Controllers framework for Web Sites and Progressive Web Apps.

### [@pelagiccreatures/sargasso](https://www.npmjs.com/package/@pelagiccreatures/sargasso)


```
@author Michael Rhodes (except where noted)
@license MIT
Made in Barbados 🇧🇧 Copyright © 2020-2022 Michael Rhodes
```

### Sargasso implements modern tools for:
* Web pages
* PWA (Progressive Web Apps)
* SPA (single-page applications)

### Key features
* Element controller management for creation and clean destruction of custom elements as content changes
* Fast, Debounced UI Events ('resize','scroll', etc.)
* PWA/SPA friendly event handlers for elements ('click', 'touch', etc.)
* Simplified CSS class & CSS style manipulation
* Web worker management and event subscriptions
* Templating & Rendering of element content which automatically re-renders when data changes

### Sargasso uses the latest javascript browser capabilities:
* Custom Elements
* Web Workers
* Weak Map metadata
* Animation Frames for clean page updates
* Proxy / Reflect for Observable data
* Template literals and rendering tools such as [lit-html](https://lit-html.polymer-project.org/)
* Shadow DOM

The result is lean (<50k), highly performant and clean library that simplifies the implementation of the complex technologies behind modern progressive web apps and web sites.

The Sargasso ecosystem includes modules for:

| NPM | Capabilities |
| --- | --- |
| [@pelagiccreatures/flyingfish](https://www.npmjs.com/package/@pelagiccreatures/flyingfish) | Lazy loaded images and element backgrounds using web workers |
| [@pelagiccreatures/tropicbird](https://www.npmjs.com/package/@pelagiccreatures/tropicbird) | PWA friendly Material Design components |
| [@pelagiccreatures/molamola](https://www.npmjs.com/package/@pelagiccreatures/molamola) | PWA friendly form validation & API payload management |

### Status

API Stable

We are trying to keep this project as forward looking so as to not burden this framework with lots of obsolete junk and polyfills so while it will probably not work on *every* ancient browser, it will work on any *reasonably* modern one. If you run into any problems, have questions, want to help or have any feedback let us know by opening a github issue.
