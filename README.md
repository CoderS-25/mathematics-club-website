# RSET Mathematics Club website

A single-page static website for the Mathematics Club at Rajagiri School of Engineering & Technology (RSET): Home, About, Events (open/closed tabs), Team, Gallery, Reports and Contact.

## Editing content
All content lives in `index.html`:
- **Events**: the `events` array in the script at the bottom. Each event has a title, type, dates (`start`, `end`), times (`t1`, `t2`), venue, description, contacts and a `reg` registration link (e.g. a Google Form). Events move from *Open* to *Closed* automatically after their end time.
- **Reports**: the `reps` object (keyed by event id).
- **Team**: the `team` array lists the chairperson and the club's wings (no individual member names).
- **Logo, favicon and QR codes**: in `assets/`.
- Club email: mathsclub@rajagiritech.edu.in · Instagram: @rset.mathsclub · LinkedIn: rset-mathematics-club

## Hosting on GitHub Pages
Settings → Pages → Source: *Deploy from a branch* → `main` / root. The site will be served at `https://<username>.github.io/mathematics-club-website/`.
