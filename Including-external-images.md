### How can I include images saved as pdf/png/jpg/etc.?

If your figures are saved to file already and won't be generated on the fly via R code, you can add them and control their formatting via either Markdown or LaTeX. Markdown example:

```Markdown
![Figure caption.](/path/to/figure.pdf)
```

For LaTeX, see the documentation for [\includegraphics](https://en.wikibooks.org/wiki/LaTeX/Importing_Graphics). However, if you don't want to mess with LaTeX and would like to stay within R Markdown, you can instead do the following, which will treat your image file as though it was a figure created in R code chunk:

````RMarkdown
```{r myplot2}
knitr::include_graphics("path/to/figure.pdf")
```
````

Then you can specify options on the code chunk (or allow the code chunk to inherit globally set options) to control figure alignment, size, etc. and not have to bother with LaTeX.