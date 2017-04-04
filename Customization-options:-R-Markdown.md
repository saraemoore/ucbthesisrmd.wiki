### How can I change R Markdown/knitr settings?

There are some "special" YAML fields which, in order to be changed, must be nested under

```YAML
output:
  ucbthesisrmd::ucbthesis:
```

in the header of the main R Markdown document. That's because these fields are being utilized by `rmarkdown::pdf_document()` (via `ucbthesisrmd::ucbthesis()`) instead of being piped into template.tex like the top-level YAML fields. For example, to change `fig_width` (7 inches by default), `fig_height` (5 inches by default), `highlight` ("pygments" by default), and `citation_package` ("biblatex" by default), add these as subitems, like so:

```YAML
output:
  ucbthesisrmd::ucbthesis:
    fig_width: 6
    fig_height: 4
    highlight: default
    citation_package: natbib
```

See `?ucbthesisrmd::ucbthesis` and `?rmarkdown::pdf_document` for more information on the available fields.

Note that any fields for R Markdown settings which are passed along to knitr (such as `fig_width`, `fig_height`, `fig_crop`, and `dev`) can still be overridden within the R Markdown documents themselves. Above, `fig_width: 6` and `fig_height: 4` serve as default settings. These parameters could be instead/also be set at the beginning of your main R Markdown document:

````RMarkdown
```{r setopts, echo=FALSE, cache=FALSE}
knitr::opts_chunk$set(fig.height=5, fig.width=5)
```
````

You might also/instead want change the options for a particular R code chunk, like so:

````RMarkdown
```{r myplot, fig.height=6}
# code to print plot here
```
````
