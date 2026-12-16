# Buffering Creative

The public studio and documentation site. The site uses static HTML and CSS and has no build step.

## Preview locally

From the repository root, run `python -m http.server 8000 --bind 127.0.0.1` and open `http://127.0.0.1:8000/`. GitHub Pages serves `404.html` for unknown URLs.

## Publish

In the website repository, open **Settings → Pages** and set **Source** to **Deploy from a branch**. Select **main** and **/(root)**. Save and enable **Enforce HTTPS** when available.

## Maintain

- Edit `index.html` for studio, project, and support content.
- Add verified public product information under `documentation/`. Add new public pages to `sitemap.xml`.
- The studio mark comes from the official GitHub organization profile. Replace it and regenerate the 48-pixel favicon together if the studio supplies a new master.
- The hero and domain artwork is editorial. Replace domain artwork with approved product imagery when available.
