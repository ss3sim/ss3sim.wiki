Here, you will find a guide for users who wish to aid in the [development](minutes) of ss3sim.

## [Coding style](Style-and-best-practices)
* Guides
  * Follow the [tidyverse style guide](https://style.tidyverse.org)
  * References on R package development from Hadley's book [R Packages](http://r-pkgs.had.co.nz)
  * [Advanced R](http://adv-r.had.co.nz)
  * [CRAN page](http://cran.r-project.org/doc/manuals/r-release/R-exts.html)
  * [Semantic versioning](https://semver.org/)
* Code rules
  * Use `vapply` or `lapply` instead of `sapply` because `sapply` is not consistent in the what class of object it returns (not yet implemented in the package)
  * Use `[` rather than `subset` because `subset` will lead to unassigned objects, i.e., R will not know where the column vector name in the `subset` call comes from
  * Use `<-` rather than `=` to assign objects
  * Use `seq_len(NROW(x))` or `seq_along(x)` rather than `1:NROW(x)` or `1:length(x)`
  * [Importing functions from other packages in ss3sim functions](Importing-functions-from-other-packages)

## Master vs. development branch
* Master branch is always pushed to CRAN with a new version number
* Change the following code:
  1. DESCRIPTION.md: the development branch contains the line `Remotes: github::r4ss/r4ss` to track the most up-to-date version of r4ss
  2. .Rbuildignore: the master branch contains the line `^inst/bin/.*$` to remove the executables from the install

## [CRAN checklist](cran-checklist)

## Travis-CI

- [Explanation of Travis Continued Integration](Explanation-of-Travis-CI)
- [.yaml](https://jef.works/blog/2019/02/17/automate-testing-of-your-R-package/)

## Other pages

- [Standards for collaborative writing in Markdown](Standards-for-collaborative-writing-in-markdown)
- [Git workflow](Git-Workflow)
- [Developing the package locally](Developing-the-package-locally)
- [Rbuildignore syntax explained](Rbuildignore-syntax-explained)
- [Unit testing](Unit-testing)
- [Working with the vignettes](Working-with-the-vignettes)