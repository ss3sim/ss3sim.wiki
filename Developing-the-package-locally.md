If you're working with the package locally, then the `R` package `devtools` is your friend.

[These notes](http://bit.ly/pkgsrez3) by Hadley Wickham are very useful. Also see the section on package development in the [in-progress book](https://github.com/hadley/devtools/wiki) by Hadley.

Some functions you may want to use:  
(These assume you're in the base folder `ss3sim`.)

```r
library(devtools)
install() # re-installs the package; you'll want to follow with library(ss3sim)
load_all() # quickly reloads functions, but this doesn't work well with the package data
document() # runs Roxygen2 to re-generate the documentation
dev_help("my_function") # to preview the documentation; only works in RStudio
```