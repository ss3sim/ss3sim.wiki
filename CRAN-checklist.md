A checklist of important things to do before submitting to CRAN based on thoughts by [Kamil Wais](https://kalimu.github.io/post/checklist-for-r-package-submission-to-cran/). For complete instructions see the recommendations from [Hadley](http://r-pkgs.had.co.nz/release.html).

* Software
  - [ ] Update R
  - [ ] Update all associated packages
* Files
  - [ ] .\R\ss3sim.R
  - [ ] .rbuildignore
  - [ ] .rinstignore
  - [ ] README.md
  - [ ] LICENSE
  - [ ] NEWS.md: Categorize points into major changes, minor changes, bug fixes
  - [ ] DESCRIPTION: Update Version field (major.minor.patch.dev), Date field, Add new co-authors
  - [ ] cran-comments.md: explain ERRORs, WARNINGs, NOTEs; use `tools::package_dependencies("ss3sim", reverse = TRUE)
` to find any downstream dependencies; update what builds were done prior to submitting ; `use_cran_comments(open = rlang::is_interactive())` to generate an initial file
* Code
  - [ ] Deprecate old functions and arguments with .Deprecated()
  - [ ] If devtools functions do not, work use: tools::dependsOnPkgs()
  - [ ] Use utils::globalVariables() in the package R file
  - [ ] Import undefined globals
  - [ ] Check spelling in the package with spelling::spell_check_package(".")
  - [ ] Use goodpractice::gp()
  - [ ] Check tests
  - [ ] Check examples
* Vignettes
  - [ ] Update vignettes
  - [ ] Build vignettes
    - [ ] build the package
    - [ ] install.packages(“../packageName_2.0.90002.tar.gz”, repos = NULL, type = “source”)
    - [ ] Use browseVignettes(“packageName”)
* Check
  - [ ] Run a R CMD check locally with –as-cran option
  - [ ] error regarding qpdf missing, then 
    - [ ] View(Sys.getenv(“PATH”))
    - [ ] Sys.which(Sys.getenv(“R_QPDF”, “qpdf”))
  - [ ] On R release version via devtools::check_win_release()
  - [ ] On R devel version via devtools::check_win_devel()
  - [ ] Run a R CMD check on Ubuntu use_travis()
* Build configuration for R devel and release versions
```
language: R
cache: packages
warnings_are_errors: true
sudo: required
r:
  - release
  - devel 
```
  - [ ] Run again a R CMD check locally
  - [ ] Use devtools::check(cleanup = FALSE, args = c('--as-cran')).
* Github
  - [ ] Push all necessary commits to GitHub
  - [ ] Ensure master is the most up-to-date branch
* Submit 
  - [ ] Use devtools::release(check = TRUE)
  - [ ] Confirm submission via link in the mail
* Resubmission
  - [ ] Check results of submission in all CRAN checks (from http://cran.r-project.org/web/packages)
  - [ ] Check results in comments inside the e-mail from CRAN
  - [ ] Fix what needs to be fixed
  - [ ] Consider increasing version number
  - [ ] Check everything again.
  - [ ] Add Resubmission section at the top of cran-comments.md
  ```
  ## Resubmission
  This is a resubmission. In this version I have
  ```
  - [ ] Push changes to GitHub repo.
  - [ ] Resubmit to CRAN using devtools::submit_cran().
* Success
  - [ ] Create a new release with tag version on GitHub repo
  - [ ] Copy and paste the contents of the relevant NEWS.md section into the release notes
  - [ ] Increment the version of the package in the DESCRIPTION file (to X.X.X.9000).
  - [ ] Promote your package
  - [ ] Update this checklist