All vignettes are in `vignettes` folder in RMarkdown format. See <http://r-pkgs.had.co.nz/vignettes.html>

To remotely install the package and build the vignettes:
` devtools::install_github("ss3sim/ss3sim", build_vignettes = TRUE)`

To locally install and build vignettes:
`devtools::install(build_vignettes = TRUE)`

When ss3sim is installed and loaded, vignettes can be read with `browseVignettes("ss3sim")`.

Or, to just build the vignettes:
`devtools::devtools::build_vignettes()`

Then look for the .html files in `inst/doc` and open them in a browser.

You can preview a vignette when you're working on it with: `rmarkdown::render("introduction.Rmd)`  (for example).