# Legacy R Markdown source

The live handbook has migrated to Quarto. Make new content changes in the repository's `quarto/` folder and render that project into `docs/`.

These R Markdown files are retained temporarily as a migration fallback and should not be used to publish the live website.

## Legacy rendering instructions

Edit the `.Rmd` files in this folder. Then, from R or RStudio, run:

```r
rmarkdown::render_site()
```

This writes the HTML website to the repository's `docs/` folder. GitHub Pages can be configured to publish from the `main` branch and `/docs` folder.

Do not upload raw mass-spectrometry files to this repository. Link to approved shared storage instead.
