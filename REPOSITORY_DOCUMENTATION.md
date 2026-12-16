# Working on nickanderson.us

Edit the R Markdown sources in the repository root. GitHub Pages serves the rendered files in [docs/](docs/). Changes made only to generated HTML can disappear on the next render.

## Find the source

| To change | Start with |
|---|---|
| Home page and biography | [index.Rmd](index.Rmd) and [about.Rmd](about.Rmd) |
| Research and The New School | [research.Rmd](research.Rmd) and [tnse.Rmd](tnse.Rmd) |
| Project descriptions, data and AI tools | [projects.Rmd](projects.Rmd), [data.Rmd](data.Rmd) and [aitools.Rmd](aitools.Rmd) |
| Contact page | [contact.Rmd](contact.Rmd) |
| Navigation and output directory | [_site.yml](_site.yml) |
| Shared styling and page elements | [styles.css](styles.css), [_head.html](_head.html) and [_after_body.html](_after_body.html) |
| Static pages and metadata that must survive a render | [site_static/](site_static/) |

## Rebuild locally

From the root, run `rmarkdown::render_site()` in R. Then run `python tools/restore_statics.py` from the same directory in a terminal. The [restore script](tools/restore_statics.py) copies the static assets back into the output directory and removes build tools copied by the renderer.

Check the rendered navigation and the redirect from `docs/economichistory.html` to `research.html` before publishing. The redirect source lives in [site_static/economichistory.html](site_static/economichistory.html). Keep the custom domain in [CNAME](CNAME). Review `git diff --stat` for unexpected generated changes.
