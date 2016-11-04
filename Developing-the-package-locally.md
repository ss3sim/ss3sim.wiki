If you're working with the package locally, then the `R` package `devtools` is your friend.

[These notes](http://bit.ly/pkgsrez3) by Hadley Wickham are very useful. Also see Hadley's book [R Packages](http://r-pkgs.had.co.nz).

Some functions you may want to use:  
(These assume you're in the base folder `ss3sim`.)

```r
library(devtools)
install() # re-installs the package and reloads it by default
load_all() # quickly reloads functions simulating a full install (not everything will work)
document() # runs Roxygen2 to re-generate the documentation
dev_help("my_function") # to preview the documentation
```

Do not try to develop and run in parallel at the same time. To run scenarios in parallel you must install from github, i.e., `devtools::install_github("ss3sim/ss3sim")` or from `CRAN`.

If you're using RStudio (and you might want to consider using RStudio even just for when you're doing R package development), there are built in menu items (and keyboard shortcuts!) for all these common devtools functions. RStudio will reload changed files so you can always edit files in some other editor (Vim, Emacs, SublimeText...) and use RStudio as your base for building and testing the package.