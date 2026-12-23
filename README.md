# RSET Mathematics Club website

A single-page static website for the Mathematics Club at Rajagiri School of Engineering & Technology (RSET): Home, About, Events (open/closed tabs), Team, Gallery, Reports and Contact.

## Editing content
All content lives in `index.html`:
- **Registration links**: in `index.html`, find the comment `REGISTRATION LINKS` and paste each Google Form URL into that event's `reg:''` field. Until then the event shows "Registration opens soon".
- **Events**: the `events` array in the script at the bottom. Each event has a title, type, dates (`start`, `end`), times (`t1`, `t2`), venue, description, contacts and a `reg` registration link (e.g. a Google Form). Events move from *Open* to *Closed* automatically after their end time.
- **Event reports**: listed automatically on the Reports page for every closed event.
- **Team**: the `faculty`, `leaders`, `heads` and `studentReps` arrays (Executive Committee 2026–27). Each person can have `bio` (back of the flip card), `li` (LinkedIn link) and `photo`. Photos live in `assets/team/`; they were cropped from the committee poster, so swap in sharper photos with the same file names when you have them.
- **What we do**: the `dos` array; the flagship All Kerala Maths Quiz block is in the About section HTML.
- **Gallery**: put photos in `assets/gallery/` and list them in the `photos` array (`{src, cap}`); they replace the maths tiles in the two moving rows. The event cards below use the `pastEv` array; set `photo` on each.
- **Annual reports**: the `annual` array. Put PDFs in `assets/reports/` and set `file` to the path.
- **Logo, favicon and QR codes**: in `assets/`.
- Club email: mathsclub@rajagiritech.edu.in · Instagram: @rset.mathsclub · LinkedIn: rset-mathematics-club

## Hosting on GitHub Pages
Settings → Pages → Source: *Deploy from a branch* → `main` / root. The site will be served at `https://<username>.github.io/mathematics-club-website/`.
