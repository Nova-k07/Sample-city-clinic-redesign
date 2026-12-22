# Sample City Clinic redesign

A responsive, single-file HTML/CSS/JavaScript prototype based on the supplied `frontend_starter.html`.

## Run locally
Open `index.html` in a browser. No build tools or dependencies are required. Google Fonts are optional; system fallbacks are defined.

## Features
- Responsive layouts for narrow phones, tablets and desktop
- Light/dark theme toggle (preference stored locally)
- Doctor availability filter, including a no-results state
- Doctor card booking shortcuts that prefill the appointment form
- Appointment form validation, focus/error/loading/success states
- Semantic sections, labelled inputs, keyboard focus styling, live status announcements and reduced-motion support
- Theme sheet included on the page under “Design system & theme sheet”

## Important prototype note
The clinic, staff and contact data are fictional. The form is front-end only: it does not transmit or store patient information. The emergency number `00000 00000` is sample content and must be replaced and verified before any real publication. This prototype is not an emergency service.

See `design-notes.md` for the UI review, palette, design decisions and AI-use statement. See `screenshots/` for reference captures.

## Publish it

A live URL and a hosted GitHub repository cannot be created from this local workspace because it is not connected to your hosting or GitHub account. To publish:

1. **Netlify:** sign in, choose **Add new site → Deploy manually**, and drag the `clinic-redesign` folder into the deploy area. Netlify will provide the live URL.
2. **GitHub:** create a new empty repository, upload the contents of this folder (or run `git init`, `git add .`, `git commit -m "Redesign Sample City Clinic"`, add your repository as `origin`, then `git push -u origin main`).
3. **GitHub Pages:** after pushing, open the repository's **Settings → Pages**, choose the `main` branch and `/ (root)` folder, and save. GitHub will show the published URL.
