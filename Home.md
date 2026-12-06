# Curiosities Magazine

Curiosities Magazine is a responsive website template for a magazine that also sells products, built with HTML and CSS. It was made as a university project for an internet technologies course, under the rule of using only HTML and CSS for layout and interaction.

**Live demo:** https://projekt1.dawidolko.pl

## Features

- 15 content pages plus a 404 page: home, product listing, three product pages, three per-product checkout pages, a shared payment page, gallery, services, about, FAQ, contact and privacy
- One stylesheet per page in `css/` (`styleIndex.css`, `styleGallery.css`, `stylePay.css` and so on)
- Contact and payment forms that use built-in browser validation (`required`, `pattern`); they submit to `#thankyou` and send nothing
- Schema.org JSON-LD blocks on most pages
- A KSS style guide of the stylesheets in `kss/styleguide/`, generated with kss-node
- Accessibility panel (text size, contrast, font, motion) on every page

## Tech stack

- HTML5 and CSS3, self-hosted Roboto fonts
- No package.json, no build tool and no dependencies
- Two small scripts: the shared accessibility panel and `js/slider.js` on the home page

The site is a set of flat HTML pages that link to each other, so there is no separate Architecture page.

## Documentation

- [README_POLISH.md](https://github.com/dawidolko/CuriositiesMagazine-Project-HTML-CSS/blob/main/README_POLISH.md) - the original Polish project description
- [docs/Documentation.pdf](https://github.com/dawidolko/CuriositiesMagazine-Project-HTML-CSS/blob/main/docs/Documentation.pdf) - course documentation with validation, responsiveness and SEO notes
- [kss/](https://github.com/dawidolko/CuriositiesMagazine-Project-HTML-CSS/tree/main/kss) - pages, stylesheets and the generated style guide

Licence: MIT ([LICENSE](https://github.com/dawidolko/CuriositiesMagazine-Project-HTML-CSS/blob/main/LICENSE)).

## Pages

- [[Getting Started|Getting-Started]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
