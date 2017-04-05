1. [How can I include images saved as pdf/png/jpg/etc.?](#how-can-i-include-images-saved-as-pdfpngjpgetc)
2. [How can I ensure that the figures in my document meet the Grad Division's 8 point font rule?](#how-can-i-ensure-that-the-figures-in-my-document-meet-the-grad-divisions-8-point-font-rule)

## How can I include images saved as pdf/png/jpg/etc.?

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

## How can I ensure that the figures in my document meet the Grad Division's 8 point font rule?

Unfortunately, controlling the exact font size in resulting figures is beyond the scope of an R Markdown template. Here are a couple of approaches to be sure that the figures in your resulting document meet the font size requirements ("8-point or larger") required by the Grad Division.

### Method 1: just use ggplot2

ggplot2 makes specifying a different font size (in "point" units) very easy. The `base_size` argument of any of the [`theme_*()` functions](http://docs.ggplot2.org/current/ggtheme.html) sets the default font size for the plot, and by default all components are some multiple of this size (between 80% and 120%). Note that `base_size` is, by default, either 11 pt or 12 pt (depending on the theme), and if no textual component is smaller than 80% of `base_size`, a `base_size` of 11 pt or larger should be fine as a rule of thumb.

If you want to set sizes in "point" units for individual components manually, this is possible via [`theme()`](http://docs.ggplot2.org/current/theme.html). For example, to manually set the axis text size to 12 pt regardless of `base_size`: `theme(axis.text = element_text(size = 12))`.

You can go through the source code of ggplot2 to check the default multipliers for each component (which vary by theme).  That information should all be in [theme-defaults.r](https://github.com/tidyverse/ggplot2/blob/master/R/theme-defaults.r). For example, `size = rel(0.8)` indicates that a textual component will be rendered at 80% of `base_size`.

### Method 2: trial-and-error

If you're paranoid about font sizes and/or you're not using ggplot2, try the following:

1. Within the R Markdown document, for any code chunk that generates a figure, use a device (knitr option `dev`) which keeps the resulting graphic as vector. This includes `pdf` (the default device) and `tikz`. This means that any text in the graphics will render as text in your final document (not as part of an image).
    * To use `tikz`, install the R package tikzDevice ([CRAN](https://CRAN.R-project.org/package=tikzDevice), [github](https://github.com/yihui/tikzDevice)) and use it in combination with its knitr chunk option `dev='tikz'` to output all figures as "native" TeX graphics. The font face/family in resulting graphics will be the same as that of the rest of your document. See examples of this in the default contents of the template in this package (chap1.Rmd demonstrates its use with drawing a DAG, while chap2.Rmd contains a more typical example, with ggplot2).
2. Using Acrobat Pro or some other PDF editing software, check the font size of suspiciously small text components of each plot to be sure they meet the 8 pt requirement.  In Acrobat Pro, one way to check this is via Tools &rarr; Content &rarr; Edit Document Text, then right-click on the text of interest and select Properties.

This "checking" procedure is not very elegant, but it's one way to be absolutely certain that the final document is "up to code." It might be tricky to precisely control font size if you're including figures that were already saved as PDF, but hopefully if they stay vector they'll be ok, and this way you can always check the final product if needed.
