---

# Update
**CnD documentation has moved to https://sidprasad.github.io/copeanddrag/**

---

# Dev Guide

This wiki serves as a dev guide for users contributing to Cope and Drag.
- Cope and Drag is built to be easily deployed as an ExpressJs web application.

#### Prerequisites

- Node.js 
- npm

#### Installation

1. Clone this repository
2. Install dependencies: `npm install`
3. Run in `dev` mode: `npm run dev`. This will make the CnD server available on localhost:3000
4. Build/ in production mode.
   1.  `npm run build` This will compile the entire server into the `/dist` folder. This folder is portable and can be copied over to various targets.
   2.  `npm start` (or `node index dist/index.js`). This makes the CnD server available on localhost:3000
   

### Docs

Docs are built using `mkdocs`, out of the `/docs` folder. They are deployed via GitHub pages, and can be deployed via:

`mkdocs gh-deploy`


### Technical Documents

- A [2024 preprint on Cope and Drag](https://arxiv.org/html/2412.03310v1)