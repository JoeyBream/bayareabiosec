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

Visual thesis: quiet forest green, warm serif typography, spacious editorial layout inspired by Sentio, paired with the published Luma artwork.

Content plan: calendar description and title; existing event introduction; October 27 event and schedule; October 13 event link; host links; calendar Follow link.

Interaction thesis: a brief text entrance, subtle artwork zoom, and raised join link on hover. Reduced motion is respected.

Copy sources checked October 21, 2026:
- https://luma.com/bay-area-biosec
- https://luma.com/s1ltny2j
- https://luma.com/tv0ho16s

All visible wording comes from those published pages. Upcoming, Past, Events, Follow and Request to Join are existing Luma labels. Decorative arrows are the only additional symbols. The event artwork is downloaded from the October 27 listing. No Ralston event copy has been invented.

Reference: https://sentioai.org (layout inspiration only).
