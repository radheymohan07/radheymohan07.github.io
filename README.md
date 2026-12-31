# Radhey Mohan (Varun) — Portfolio

Studio-grade static portfolio for a Junior Unreal Engine 5 Environment Artist & Level Designer.
Pure HTML5 + CSS3 + minimal vanilla JS. **No frameworks, no build step** — GitHub Pages serves it directly from `main`.

**Live site:** https://radheymohan07.github.io

## File map

```
index.html                     All page content (nav, hero, projects, skills, about, footer, modals)
css/style.css                  Dark studio theme, responsive layout, hover transitions
js/main.js                     Mobile nav toggle, project modals, footer year (~40 lines)
assets/zero-lab.svg            16:9 placeholder key art — Zero Lab
assets/blood-oath.svg          16:9 placeholder key art — Blood Oath
assets/upcoming.svg            16:9 placeholder — Project 3 (currently commented out)
assets/favicon.svg             RM monogram favicon
assets/Radhey_Mohan_Resume.pdf Placeholder resume — replace with your real PDF
.nojekyll                      Tells GitHub Pages to serve files as-is
```

## How to swap the placeholder images

1. Export a **1280×720 (16:9)** capture from UE5 as `.jpg` or `.webp` (aim for under ~300 KB each).
2. Drop it into `assets/`, e.g. `assets/zero-lab.jpg`.
3. In `index.html`, search for `assets/zero-lab.svg` and update **both** occurrences (project card + breakdown modal) to `assets/zero-lab.jpg`. Do the same for `blood-oath` (2 occurrences).
4. Update the `alt` text to describe the actual shot, and optionally update the `og:image` meta tag in `<head>` to your best key art.
5. Commit & push to `main` — Pages redeploys automatically in ~1 minute.

## How to swap the resume PDF

Replace `assets/Radhey_Mohan_Resume.pdf` with your real resume **using the exact same filename**.
Both "Resume" buttons (nav + footer) already point to it — no HTML edits needed.

## Contact links

All contact links are live (no placeholders):
- Email: `radheymohan.ue5@gmail.com`
- LinkedIn: https://www.linkedin.com/in/radhey-mohan-87688b357
- ArtStation: https://radheymohan.artstation.com
- GitHub: https://github.com/radheymohan07

To change them later, edit the `contact-links` list in the footer of `index.html`.
The Zero Lab modal also has a "View Full Breakdown on ArtStation" button linking to the ArtStation profile.

## How to enable Project 3 (Coming Soon card)

In `index.html`, remove the comment markers around:
1. the `Project 3: UPCOMING` `<article>` block in the projects grid, and
2. the matching `Project 3 modal` `<dialog>` block near the bottom.

Then swap `assets/upcoming.svg` for real key art and add a "View Breakdown" button with `data-modal="modal-upcoming"` if you want a modal for it.

## Local preview

No tooling required. Either open `index.html` directly, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deployment

GitHub Pages → Settings → Pages → **Deploy from a branch** → `main` / `/ (root)`.
Every push to `main` redeploys automatically. `.nojekyll` ensures assets are served untouched.
