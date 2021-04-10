

This wiki page provides a collection of links to ressources considered
to be useful in the context of writing API clients in R the way we did.

> The list is created dynamically and has no claim to completeness
> (and consequently the failure to mention sources is in no way due to bad will).
> Additions are most welcome :pray: 🙂 

Useful for general introduction and concepts are:

- [R packages book](https://r-pkgs.org/intro.html): provides a  good introduction
  and overview.
- [ropensci package guide](https://devguide.ropensci.org/building.html): could be
  really useful to check out for _best practices_.
- [rhub blog](https://blog.r-hub.io/): contains more technical/advanced blog posts
  about R package development



## APIs, data standards, and structures

- [XLSForm](https://xlsform.org/en/): "a standard to help simplify the authoring
  of forms in Excel."
## CI/CD & GitHub Actions

- [GitHub Actions Tutorial - Basic Concepts and CI/CD Pipeline with Docker](https://www.youtube.com/watch?v=R8_veQiYBjI) by Nana Janashia

## CI/CD & GitHub Actions

- [GitHub Actions Tutorial - Basic Concepts and CI/CD Pipeline with Docker](https://www.youtube.com/watch?v=R8_veQiYBjI) by Nana Janashia



## Git

- Git branching workflows: https://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows
- A gist on branching: https://gist.github.com/digitaljhelms/4287848
- Blogpost on git branch naming conventions: 
  https://deepsource.io/blog/git-branch-naming-conventions/
- Another blogpost on git branch naming conventions / best practices:
  https://codingsight.com/git-branching-naming-convention-best-practices/


## OOP (general / with R6)

**OOP design patterns, etc**


- [Beyond design patterns and principles](https://www.youtube.com/watch?v=efkObNHqMFk)
  by Matthias Noback. Here are the [slides](https://de.slideshare.net/matthiasnoback/dpc-2019-amsterdam-beyond-design-patterns-and-principles-writing-good-oo-code).
  It's a PHP conference, but the content is agnostic to the language (to some extent).
- [The R6 Class System](https://www.youtube.com/watch?v=3GEFd8rZQgY) by Winston
  Chang, useR 2017 :movie_camera:
- [The Unified modelling language (UML)](https://www.tutorialspoint.com/object_oriented_analysis_design/ooad_uml_basic_notation.htm)


**The `R6` package**

- [Chapter on R6](https://adv-r.hadley.nz/r6.html) in _Advanced R_
- Package vignette on [documenting R6 classes](https://cran.r-project.org/web/packages/roxygen2/vignettes/rd.html)
- Example package: [stan-dev/cmdstanr](https://github.com/stan-dev/cmdstanr)
- Active bindings, a [blogpost by Colin Fay](https://colinfay.me/ractivebinfing/)
- Active bindings, a [blogpost by Collin Erickson](https://collinerickson.github.io/2018/01/10/using-active-bindings-in-r6-classes/)




## Testing

### Unit testing

- Introductory [chapter](https://r-pkgs.org/tests.html) in _R Packages_ book
- Introductory [blogpost by Karl Broman](https://kbroman.org/pkg_primer/pages/tests.html)
- [`testthat`](https://testthat.r-lib.org/) :package:
- [`mockery`](https://github.com/r-lib/mockery) :package:, see also
  the [vignette](https://cran.r-project.org/web/packages/mockery/vignettes/mocks-and-testthat.html)
- [`autotest`](https://ropenscilabs.github.io/autotest/) :package:

### Http testing

- [HTTP testing book](https://books.ropensci.org/http-testing/index.html) by ROpenSci
- [`vcr`](https://github.com/ropensci/vcr) :package:


*** 

## Other intersting R packages

**Argument checking in R functions**

- [`assertr`](https://docs.ropensci.org/assertr/) :package:
- [`assertthat`](https://github.com/hadley/assertthat) :package:
- [`checkmate`](https://mllg.github.io/checkmate/index.html) :package:


