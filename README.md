# Sidak Singh — personal site

A static site: one `index.html`, self-hosted fonts in `assets/fonts/`, the CV as `Sidak_Singh.pdf`, and `favicon.svg`. No build step and no dependencies.

## Preview locally

Open `index.html` in a browser, or run `python3 -m http.server 8000` in this folder and visit http://localhost:8000.

## Things to fill in

- **Lightyear live link:** in `index.html`, find the Lightyear plate (id="lightyear") and add `<a class="more" href="YOUR_URL">Visit Lightyear</a>` next to "See the code".
- **Repo links:** each project's "See the code" link points to github.com/sidak-sethi. Replace each one with the project's own repo URL.
- **Updating the CV:** replace `Sidak_Singh.pdf` with the new file, keeping the same name.

## Deploy

Deploys to Railway as a static site with no build step.
