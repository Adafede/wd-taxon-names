# A Short Survey of Wikidata’s Specific Epithets

The query (https://w.wiki/5UJq) was performed on 2022-07-18; the number of rows
it returned and all other figures are computed in `index.qmd` and shown in the
rendered note (https://adafede.github.io/wd-taxon-names/).
Results are available on Zenodo (https://doi.org/10.5281/zenodo.6873162).

## Render

`index.html` is the rendered note, tracked with its `index_files/`. To rebuild it, install
[Quarto](https://quarto.org/) and R with ggplot2, jsonlite, knitr, rmarkdown, scales, stringr, svglite and tidytable, then run:

```bash
quarto render index.qmd
```

The query results are downloaded from Zenodo on each render.
