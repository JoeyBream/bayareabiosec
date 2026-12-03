# Bay Area Biosecurity website

The public site is https://bayareabiosec.org, hosted on Vercel. Domain registration, DNS and email remain with Hostinger.

Static HTML and CSS. No build step, analytics, cookies, or form backend.

## Making changes

- Edit `index.html` for event details and links, and `style.css` for styling.
- Use only wording already published on the Bay Area Biosecurity Luma calendar or event pages.
- Keep public artwork in `assets/`. Do not add attendee exports, feedback data, grant applications, account screenshots or credentials to this repository.
- Preview locally with `python3 -m http.server 8765`, then open http://localhost:8765.
- Open a pull request for review before merging to `main`.

Vercel project: `joeybreams-projects/website`, connected to `JoeyBream/bayareabiosec`. The production branch is `main`; pushes to `main` automatically deploy the public site.

## Between seasons

While there's no upcoming event, the homepage shows a Season 1 poster strip (`<section class="next season">`) with a "Follow on Luma for Season 2" button. Each poster links to that event on `past-events.html` (`#s1-01` … `#s1-04`). The Season 1 hosts are credited in that block and in the archive's season header, since future seasons may have different hosts. The site footer is a general "Get in touch".

When the next event is announced, replace the Season 1 strip with a Next event block (below). Git history has the last one, from commit `13c27f6`.

## Updating the next event

Everything lives in the `<section class="next">` block in `index.html`. From the Luma event page, update:

1. The link (`href` on `.event`)
2. The artwork: save the event's cover image as `assets/event-NN.jpg` (about 480px, JPEG) and point the `img` at it
3. The title (`.event-title`), date and time (`.event-when`) and place (`.event-where`)

Or paste the Luma link to Claude and ask it to update the next event. When there's no upcoming event, point the block at the calendar (https://luma.com/bay-area-biosec) instead.

When an event ends, add it to the top of its season on `past-events.html` (newest first) with an id, date, Luma link, title and talks. Start a new season with another `season-head` block.

## Design

Sketch-driven, one page: title + blurb with a rotating feature image, next event, past speakers' logos, hosts and contact.

- Type: at most three sizes per font, set as variables at the top of `style.css` (`--small`, `--body`, `--lead` for Fira Sans; `--heading`, `--heading-lg`, `--title` for Newake). Use those rather than adding new sizes.
- Colours: brand green `#0d6c4c`, near-black `#0a120c` (event bar, rules, hovers), white type.
- Fonts (self-hosted, subset to basic Latin): Newake for headings (`assets/fonts/newake.woff2`, licensed from Indieground; keep the full font files out of the repo) and Fira Sans Light/Medium for body text and buttons (OFL). Fira Sans has no → glyph in its Latin subset, so arrows are inline SVG.
- Feature images: `assets/feature/*.png` are 1-bit black-and-white drawings (dithered where they have shading) shown with `mix-blend-mode: multiply`, so the white drops out into the green. A one-line script picks one at random on each load. To add one, make it 1-bit at about 900px, save it as PNG, and add its name to the list in `index.html`.
- Speaker logos: `assets/logos/`, drawn as CSS masks (near-black `#0a120c`, white on hover), so any dark-on-transparent SVG or PNG works. Each link sets `--logo` to its file.
- No animations, no external requests. Whole page is about 200 KB.

Sources: https://luma.com/bay-area-biosec, https://luma.com/s1ltny2j, https://luma.com/tv0ho16s
