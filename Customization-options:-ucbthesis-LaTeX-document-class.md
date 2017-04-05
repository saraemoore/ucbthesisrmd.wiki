1. [How can I use this template for a MA thesis?](#how-can-i-use-this-template-for-a-ma-thesis)
2. [How do I remove the approval page?](#how-do-i-remove-the-approval-page)
3. [How do I change other elements of the ucbthesis template?](#how-do-i-change-other-elements-of-the-ucbthesis-template)

## How can I use this template for a MA thesis?

This template is designed to work with either a MA thesis or PhD dissertation. Note that the author has not tested this R package extensively with an MA thesis, but the important bits are in the LaTeX class file, which **has** been extensively tested.

**Always double-check the PDF that's produced against the [thesis submission guidelines](http://grad.berkeley.edu/academic-progress/thesis/)!** These change from time to time so there's always a possibility that either the [LaTeX class](http://math.berkeley.edu/~vojta/ucbthesis/ucbthesis.cls) needs to be updated or the version of the LaTeX cls file that's in this package is not up-to-date.

To create a MA thesis, first create a new thesis document structure with the instructions in the README under the "Usage" heading. Then change the `degree_short` YAML field in the main R Markdown document from

```YAML
degree_short: phd
```

to

```YAML
degree_short: masters
```

This YAML field just sets the option on the underlying ucbthesis LaTeX document class, as demonstrated in the [documentation for ucbthesis](https://math.berkeley.edu/~vojta/tex/ucbthesis-masters.html).

## How do I remove the approval page?

Note that, when compiling the final draft of your thesis or dissertation for electronic submission, you'll want to change the `approvalpage` YAML field in the header of the main R Markdown document from

```YAML
approvalpage: yes
```

to

```YAML
approvalpage: no
```

This ensures that the resulting document adheres to the Grad Division's requirement that the approval page **not** be included.

## How do I change other elements of the ucbthesis template?

Most advanced configuration options can be set through the YAML header of the main R Markdown document. When generated from the provided default document template, this will be prepopulated with the most interesting/useful fields, but other fields exist.  A full list of available YAML fields for this template is not included here, but most of those not included as examples can be discovered by taking a look at [template.tex](https://github.com/saraemoore/ucbthesisrmd/blob/master/inst/rmarkdown/templates/ucbthesis/resources/template.tex) in this repository. Basically, there are a lot of optional YAML fields that template.tex checks for, and if they're defined, it uses them.
