All vignettes are in the `vignettes` folder in RMarkdown format. See <http://r-pkgs.had.co.nz/vignettes.html>. When compiled they end up in `inst/doc`/

To remotely install the package and build the vignettes:
` devtools::install_github("ss3sim/ss3sim", build_vignettes = TRUE)`

To locally install and build vignettes:
`devtools::install(build_vignettes = TRUE)`

When ss3sim is installed and loaded, vignettes can be read with `browseVignettes("ss3sim")`.

Or, to just build the vignettes (i.e. what you, as a developer would usually use):
`devtools::devtools::build_vignettes()`

Then look for the `.html` files in `inst/doc` and open them in a browser.

You can preview a vignette when you're working on it with: `rmarkdown::render("introduction.Rmd)`  (for example).