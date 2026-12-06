# Analysis

Each piece lives in its own folder, `analysis/<slug>/`, with the page as `index.html`, so it is served at `https://tamas-borbath.eu/analysis/<slug>/`. `core-ltfba-2027/` is the reference example.

## Adding a new piece

1. Create `analysis/<slug>/index.html`. Copy the `<head>` meta block from `core-ltfba-2027/index.html` (title, description, canonical, `og:*`, JSON-LD, theme script) and change the URL, title, description and date in each tag.
2. Keep the site shell from the example: wordmark linking to `../../`, theme toggle, the "About the author" section, and the footer with its links and the "views are my own" line.
3. Make the LinkedIn preview: copy `core-ltfba-2027/og-card.html`, change the text and visual, and render `og.png` at 1200 × 630 (command in the file's header comment).
4. List the piece, newest first, in `analysis/index.html` and in the Analysis section of `/index.html`, by copying an existing `<li>` from the `<ol class="posts">` list (each holds one `<a class="card post">` card). Optionally add a line to Updates on the home page.
5. Put working files the page does not need in `sources/` (PDFs) or `screenshots/`; `.gitignore` keeps those out of the published site.
6. After deploying, paste the URL into LinkedIn's Post Inspector (https://www.linkedin.com/post-inspector/) to check the preview before posting.
