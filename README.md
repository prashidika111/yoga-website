# yoga-website
# Kotasya Bhairab Yog Dhyan Kendra

**A bilingual, story-driven website for a community yoga centre in Nagarjun, Kathmandu.**
Designed and built by me.

**Live site:** `https://YOUR-DOMAIN` · **Languages:** English and नेपाली

![Home page](docs/screenshots/01-home.png)

> This is a showcase repository. The source code is private because it is client work.

## The brief
The centre began in 2014 as classes on an open ground. Its website needed to tell that story warmly, work for members of different ages, and speak both English and Nepali.

## Design
The site was designed in Figma first, then developed in React and TypeScript, one section at a time. Each section was built to its design frame using measured positions, checked visually against it and refined before motion and the Nepali version were tuned.

| Our Journey | What Makes Us Different |
|---|---|
| ![Journey](docs/screenshots/02-journey.png) | ![Different](docs/screenshots/03-different.png) |

| Our Founder | Our Community |
|---|---|
| ![Founder](docs/screenshots/04-founder.png) | ![Community](docs/screenshots/05-community.png) |

## Highlights
- **Scroll-driven storytelling:** illustrations come into focus and the hopscotch player advances as the history unfolds.
- **Interactive photo archive:** drawer folders lift on hover and open into albums.
- **Founder's story:** a newspaper-style reading view.
- **Two languages:** a one-tap switch between English and Nepali, with Nepali typography tuned separately.
- **Details:** floating section menu, an Om loading animation and a custom 404 page.

## Built with
Figma · React 18 · TypeScript · Vite · Framer Motion · CSS container units · Playwright · Lighthouse

## Engineering notes
- **Faithful scaling:** section layouts are built on a 1440px design canvas with container query units, so compositions keep their proportions.
- **Performance:** total page weight cut from **13.4 MB to 5.6 MB** (58%) through image optimisation.
- **Lighthouse:** **99/100** desktop performance on the production build.
- **Testing:** screenshot checks from 360px to 1920px in both languages, plus keyboard testing.
- **Search and sharing:** structured business data, social preview tags and a sitemap.
- **Security:** security headers configured for static hosting.

## My role
Client communication, content organisation, information architecture, UI/UX design, front-end development, testing and release.

---

© Prashidika Upadhyay and Kotasya Bhairab Yog Dhyan Kendra. All rights reserved. Designs, photographs and content may not be reused without permission.
