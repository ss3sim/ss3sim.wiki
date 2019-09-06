Travis CI continuously tests the ss3sim package with every set of commits pushed to any branch.

If you click on the 'Details' beside a build test you'll see a log of what it's doing. Each time it's cloning the package from GitHub, installing R (!), installing the ss3sim package along with dependencies, and running R CMD check. So, you'll get the same test by running check() locally. The 'CI' stands for continuation integration (meaning continuous testing) if that wasn't clear. What it does is set by [this file](https://github.com/ss3sim/ss3sim/blob/master/.travis.yml). You can create that via the function `devtools::use_travis()`.

Lots more details here: <http://jtleek.com/protocols/travis_bioc_devel/>