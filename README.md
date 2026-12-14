# RSET Mathematics Club website

A single-page static website for the Mathematics Club at Rajagiri School of Engineering & Technology (RSET): Home, About, Events (open/closed tabs), Team, Gallery, Reports and Contact.

## Editing content
All content lives in `index.html`:
- **Events**: the `events` array in the script at the bottom. Each event has a title, type, dates (`start`, `end`), times (`t1`, `t2`), venue, description, contacts and a `reg` registration link (e.g. a Google Form). Events move from *Open* to *Closed* automatically after their end time.
- **Reports**: the `reps` object (keyed by event id).
- **Team**: the `team` object has two groups (faculty coordinators, student leads). For each person set `n` (name), `r` (role), `about`, `linkedin`, and `photo` (e.g. `assets/team/sourav.jpg`, a portrait photo around 800×880 px). Cards without a photo show a generated placeholder.
- **Annual reports**: the `annual` array. Put PDFs in `assets/reports/` and set `file` to the path.
- **Logo, favicon and QR codes**: in `assets/`.
- Club email: mathsclub@rajagiritech.edu.in · Instagram: @rset.mathsclub · LinkedIn: rset-mathematics-club

## Hosting on GitHub Pages
Settings → Pages → Source: *Deploy from a branch* → `main` / root. The site will be served at `https://<username>.github.io/mathematics-club-website/`.
