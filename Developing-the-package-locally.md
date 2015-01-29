If you're working with the package locally, then the `R` package `devtools` is your friend.

[These notes](http://bit.ly/pkgsrez3) by Hadley Wickham are very useful. Also see Hadley's book [R Packages](http://r-pkgs.had.co.nz).

Some functions you may want to use:  
(These assume you're in the base folder `ss3sim`.)

```r
library(devtools)
install() # re-installs the package and reloads it by default
load_all() # quickly reloads functions simulating a full install (not everything will work)
document() # runs Roxygen2 to re-generate the documentation
dev_help("my_function") # to preview the documentation; only works in RStudio
```