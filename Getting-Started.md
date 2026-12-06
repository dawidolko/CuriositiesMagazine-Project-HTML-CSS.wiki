# Getting Started

There is nothing to install and nothing to build.

## Clone

```bash
git clone https://github.com/dawidolko/CuriositiesMagazine-Project-HTML-CSS.git
cd CuriositiesMagazine-Project-HTML-CSS
```

## Run

```bash
python3 -m http.server   # then open http://localhost:8000
```

The README also suggests `open index.html` (macOS). That works for the pages and styles, but see [[FAQ]] for the one file that needs a server.

## Edit

- Each page has its own stylesheet in `css/`. Change `gallery.html` styles in `css/styleGallery.css`, and so on.
- `css/fonts.css` and `css/a11y.css` are shared.
- The copies in `kss/` are separate files used for the style guide. Editing `css/` does not update them.

## Tests and lint

There are no tests, no lint configuration and no style guide build script in the repo.
