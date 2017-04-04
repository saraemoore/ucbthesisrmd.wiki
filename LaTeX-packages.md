1. [Which LaTeX packages are used?](#which-latex-packages-are-used)
2. [How do I include additional LaTeX package(s)?](#how-do-i-include-additional-latex-packages)

### Which LaTeX packages are used?

Several LaTeX packages are utilized by this template. To see which ones are included, take a look at [template.tex](https://github.com/saraemoore/ucbthesisrmd/blob/master/inst/rmarkdown/templates/ucbthesis/resources/template.tex) in this repository. Specifically, the following packages are always used:

* amssymb
* amsmath
* fixltx2e
* mathspec
* hyperref

whereas the use of these packages is dependent on user-specified settings of fields/variables in the YAML front matter:

* lmodern
* indentfirst
* xeCJK
* upquote
* microtype
* natbib
* biblatex
* listings
* fancyvrb
* longtable
* booktabs
* graphicx
* grffile
* ulem
* bidi

This configuration of packages is based on the author's usage of this template. If you discover problems with this configuration, please [report them](https://github.com/saraemoore/ucbthesisrmd/issues) or [submit a pull request](https://github.com/saraemoore/ucbthesisrmd/pulls) so the template can be modified for you and for future users.

### How do I include additional LaTeX package(s)?

Use the `header-includes` field in the YAML header of the main R Markdown file to load additional LaTeX packages or add other declarations to the LaTeX document's preamble. The template ships with a few entries in this field to give users an idea of how the `header-includes` field works. Here's an expanded example that loads some additional LaTeX packages:

```YAML
header-includes:
  - \usepackage{caption}
  - \usepackage{subcaption}
  - \usepackage{bbm}
  - \def\ci{\perp\!\!\!\perp}
  - \newtheorem{theorem}{Lorem Ipsum}
  - \hyphenation{mar-gin-al-ia}
```