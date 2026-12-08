# D.U.R.I. Careers

**Department of Unnecessary Romantic Investigations** is a mobile-first interactive experience. It starts as a polished emerald-green corporate recruitment portal for a *Chief Happiness Officer* and turns, stage by stage, into a personal romantic appointment announcement with a certificate.

The whole thing is one static page. There is no backend, database, login or analytics.

## Technology

- Plain HTML, CSS and JavaScript in a single `index.html` (no framework, no build step)
- A small reducer-style state store, persisted with `localStorage`
- Google Fonts (Inter, Playfair Display, Great Vibes), loaded from Google with system-font fallbacks

## Project structure

```
duri-careers/
├── index.html   # the entire website
├── README.md
└── .nojekyll    # tells GitHub Pages to serve files as-is
```

All references are relative; there are no absolute paths, so it works under a repository subpath such as `https://<username>.github.io/duri-careers/`.

## The seven stages

1. Careers portal  2. Job description  3. Application form  4. Assessment  5. Committee deliberation  6. Official appointment announcement (five response options)  7. Appointment confirmation and certificate

Declining ("No, but thank you for asking"), asking a question or asking for time never produces the acceptance certificate.

## Run locally

Option A: double-click `index.html` to open it in your browser.

Option B (closer to real hosting), from the project folder:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Publish with GitHub Pages

1. On GitHub, create a new repository named **`duri-careers`** (public; Pages on free accounts requires public).
2. Upload the three files (`index.html`, `README.md`, `.nojekyll`) to the **`main`** branch.
   - Web: *Add file → Upload files*, drag in the files, then *Commit changes*. Make sure `.nojekyll` is included (hidden files can be skipped by some file pickers; if so, use *Add file → Create new file*, name it `.nojekyll`, and commit it empty).
   - Command line:
     ```bash
     cd duri-careers
     git init -b main
     git add .
     git commit -m "D.U.R.I. Careers"
     git remote add origin https://github.com/<username>/duri-careers.git
     git push -u origin main
     ```
3. Open the repository **Settings**.
4. Select **Pages** in the sidebar.
5. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
6. Choose branch **`main`** and folder **`/ (root)`**.
7. Click **Save** and wait a minute or two. Refresh the Pages settings screen until it shows the site is live.
8. Open the published URL: `https://<username>.github.io/duri-careers/`

### Updating the site

Edit `index.html`, then commit and push to `main` (or upload the new file through the web UI, replacing the old one). GitHub Pages republishes automatically within a couple of minutes. Hard-refresh your browser (or open a private window) if you still see the old version.

### Personalising

Search `index.html` for text such as "The Lead Investigator" (certificate signature), the stage copy, and the assessment questions (the `Q` array) to customise them.

## Privacy

- The experience is entirely client-side. Nothing is submitted to any server, and there is no analytics.
- The candidate's answers are saved with `localStorage` so a page refresh doesn't lose progress. **This data stays in the candidate's own browser. It is not transmitted to the website owner or anyone else.** You will not receive their responses.
- The question feature only **copies** text to the clipboard; the candidate must send it to you themselves.
- "Reset experience (testing)" at the bottom of the page clears the saved data. Clearing site data in the browser does the same.
- One disclosure: the page loads fonts from Google Fonts, so the visitor's browser contacts Google to fetch them (no answers are included). To avoid that, download the three font families, host them in an `assets/fonts/` folder and replace the `<link>` in `index.html`.

## Printing the certificate

On the final screen, use **Print or save certificate (PDF)**. A print stylesheet hides everything except the certificate.

## Browser support

Current Safari, Chrome, Firefox and Edge on iPhone, Android, tablet and desktop.
