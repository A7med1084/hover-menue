# Hover Menu — Solar System

An interactive, **CSS-only** hover menu with a space theme. A simple list of the Sun and the seven planets — hover any name and it takes over the whole screen.

![Hover Menu — Earth hovered](preview.jpg)

## Live Demo

**[hover.ahmedanwar.site](https://hover.ahmedanwar.site/)**

## How It Works

No JavaScript at all — the whole effect is pure CSS:

- Each list item carries its planet name in a `data-text` attribute.
- On hover, a `::after` pseudo-element prints that name with `content: attr(data-text)` as a giant background headline.
- The hovered item turns into a glowing pill, and a planet circle lights up under it with a soft shadow.
- The starry sky is a single background image behind a dark gradient.

## The Menu

Sun · Mercury · Venus · Earth · Jupiter · Saturn · Uranus · Neptune

## Built With

- HTML5
- CSS3 — pseudo-elements, `attr()`, transitions
- Normalize.css
- Font Awesome (linked and ready, via `css/all.min.css`)

## Run Locally

No build step needed — open `index.html` in your browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Project Structure

```text
hover-menue/
├── index.html            # the menu (one list, eight planets)
├── preview.jpg           # screenshot used in this README
├── icon.png              # favicon
├── css/
│   ├── hover-menue.css   # the hover effect
│   ├── normalize.css     # CSS reset
│   └── all.min.css       # Font Awesome
└── images/
    └── stars1.png        # starry background
```

## License

Released under the MIT License — see [LICENSE](LICENSE).

## Author

**Ahmed Anwar** — front-end developer
Portfolio: [ahmedanwar.site](https://www.ahmedanwar.site/)
