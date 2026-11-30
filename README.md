# UBC AIMS website

Static site for UBC Artificial Intelligence in Medicine Society. Plain HTML, CSS and JavaScript, no build step.

## Layout
- `index.html`, `specialties.html`, `work.html`, `resources.html`: the four pages. `events.html` redirects to `work.html`.
- `css/style.css`: site styles. `css/aims-theme.css`: brand colours from the UBC AIMS brand kit, loaded after `style.css`.
- `js/main.js`: theme toggle, menu, events timeline and resource library.
- `data/events.json`, `data/resources.json`: the content shown on Our work and Resources.
- `assets/`: logo, event posters, share image (`og-card.png`) and the decorative background (`network-rose.svg`).

## data/events.json
A list of events. Fields:
- `id`: unique, lowercase. Used as the link target, for example `work.html#radiology`.
- `title`, `description`: text shown on the card.
- `isoDate`: `YYYY-MM-DD`. Used for sorting, the Upcoming and Past split and the month bar.
- `date`: date text shown to visitors.
- `dateTbc`: set to `true` when the date is not confirmed. The card then shows the `date` text as written instead of a full date.
- `time`, `location`, `speaker`, `cohost`: optional.
- `poster`: optional, with `src`, `width`, `height` and `alt`.
- `link`: optional button, with `label` and `url`.
- `instagram`: list of Instagram post URLs.

## Add an event or resource
- Event: add an object to `data/events.json` with the fields above and reload `work.html`.
- Resource: add an object to `data/resources.json` with `category`, `name`, `organization`, `description` and `url`. Also add it to the plain list inside `<noscript>` in `resources.html`.

## Deploy
The site is served from GitHub Pages. Push to the repository and Pages publishes it.
