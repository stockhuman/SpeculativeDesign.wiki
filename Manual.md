# Getting Started
To build or deploy this site, first clone the `master` branch of this repository. When you've downloaded it, assuming an environment with node and npm available, execute `npm i` from a command line within that repository to install all its dependencies.

To develop locally, run `npm start`. By default, this will make the site locally interactive at http://localhost:8000/. Extra information is provided in the console to use this site on your local network (such as on a mobile device).

## Adding Pages
The `pages` directory contains all of the content that will turn into HTML. Both JS and markdown files build to HTML, and their placement in sub-folders is honoured.

Adding a **project** takes the following YAML header info:
```yaml
---
path: '/projects/<slug>'
title: '<project title>'
room: '<custom room file>'
sculpture: '<custom sculpture file>'
linkto: '/projects/<next page>'
linkfrom: '<previous page>'
linkalt: '<extra || ''>'
images: ['<paths relative /assets/img >',]
---
```
The room, images and sculpture fields are optional. It's a lot, I know, but it allows for a bespoke order in projects navigated.

---
Adding a **person** takes the following YAML header info:
```yaml
---
path: '/people/<slug>'
name: '<page title>'
cover: '<paths relative /assets/img >'
---
```

