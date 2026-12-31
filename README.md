# hayktarkhanyan.github.io

The front page of https://hayktarkhanyan.github.io/, and the files search engines only read at the root of a domain, for all project sites under it (`/lav-baner/`, `/python_math_ml_course/`, ...):

- `robots.txt` lists the sitemap of every project that has one.
- `sitemap.xml` lists this page and the front pages of projects without their own sitemap.
- `favicon.*` is the icon Google shows next to every result from this domain: the letter Ա cut out of paper; `index.html` gives the name (`WebSite` in its JSON-LD).
- `google099b7b684e9be28d.html` proves to Google Search Console that this domain is ours. It must stay, also after the check.

**A new project site:** add it to the list in `index.html`, and to `robots.txt` (if it has a sitemap) or `sitemap.xml` (if not).

Plain files, no build step: `.nojekyll` tells GitHub to serve them as they are.
