# Architecture

A set of flat HTML pages that link to each other. There is no build step, no framework and no package file: the repository is the website.

## Folder structure

```text
index.html, ourProducts.html, gallery.html, services.html,
aboutUs.html, faq.html, contact.html, privacy.html, 404.html
productFirst.html, productSecond.html, productThird.html      product pages
payFirstProduct.html, paySecondProduct.html, payThirdProduct.html, pay.html
css/        stylesheets of the pages, plus fonts, a11y and support
js/         slider.js, used on the home page
fonts/      self-hosted Roboto
img/        photographs and icons
kss/        copies of the pages and the generated KSS style guide
a11y/       accessibility panel
support/    support button
docs/       course documentation and pictures of the README
```

## Which stylesheet belongs to which page

| Pages | Stylesheet |
| --- | --- |
| Home | `css/styleIndex.css` |
| Product list | `css/styleOurProduct.css` |
| Product pages | `css/styleProductFirst.css` (first and second product), `css/styleProductThird.css` |
| Payment | `css/stylePay.css` |
| Gallery, services, about, FAQ, contact, privacy | `css/styleGallery.css`, `styleServices.css`, `styleAboutUs.css`, `styleFaq.css`, `styleContact.css`, `stylePrivacy.css` |
| All of the above | `css/fonts.css`, `css/a11y.css`, `css/support.css` |

## Key decisions

- **HTML and CSS do the work.** The course allowed only HTML and CSS for the layout and the interaction, so forms are checked by the browser itself (`required`, `pattern`).
- **Forms send nothing.** They submit to `#thankyou` on the same page.
- **Small scripts at the edge.** [`js/slider.js`](https://github.com/dawidolko/CuriositiesMagazine-Project-HTML-CSS/blob/main/js/slider.js), the accessibility panel, the support button and the install script add to the pages, which work without them.

See [[Deployment]] for how the repository is published.
