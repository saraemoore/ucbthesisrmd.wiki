## How can I use this template for a MA thesis?

This template is designed to work with either a MA thesis or PhD dissertation. Note that the author has not tested this R package extensively with an MA thesis, but the important bits are in the LaTeX class file, which **has** been extensively tested.

**Always double-check the PDF that's produced against the [thesis submission guidelines](http://grad.berkeley.edu/academic-progress/thesis/)!** These change from time to time so there's always a possibility that either the [LaTeX class](http://math.berkeley.edu/~vojta/ucbthesis/ucbthesis.cls) needs to be updated or the version of the LaTeX cls file that's in this package is not up-to-date.

To create an MA thesis, first create a new thesis document structure with the instructions in the README under the "Usage" heading. Then change the `degree_short` YAML field in the main R Markdown document from

```YAML
degree_short: phd
```

to

```YAML
degree_short: masters
```

This YAML field just sets the option on the underlying ucbthesis LaTeX document class, as demonstrated in the [documentation for ucbthesis](https://math.berkeley.edu/~vojta/tex/ucbthesis-masters.html).