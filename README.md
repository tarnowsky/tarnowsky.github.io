# tarnowsky.github.io

Personal site of Michał Tarnowski. Plain static HTML and CSS, no build step. GitHub Pages publishes the `main` branch.

## Layout

- `index.html` and `pl/index.html`: home page in English (default) and Polish.
- `cv/index.html` and `pl/cv/index.html`: CV in English and Polish.
- `assets/css/site.css`: all styles.
- `assets/fonts/`: Archivo (SIL Open Font License, see `Archivo-OFL.txt`).

## Preview locally

```bash
python3 -m http.server 4173
```

Then open http://localhost:4173. A server is needed because asset paths start at the site root.

## Add a project

Every project appears twice: once in `index.html` and once in `pl/index.html`.

- A project is an `<li>` in the "Projects" list: a name (linked when there is a URL), a status, and one line.
- The status is `<span class="status" data-status="done">` with the year it was finished, or `data-status="wip"` with the text "in progress". Copy the icon from an existing entry of the same status.

Keep the copy short and factual: what the thing is, then the stack.
