What if you need to use a function from another package? Normally you might attach all the functions from a package with a call to `library()`. This is a bad practice in the context of writing an R package. We shouldn't be attaching other packages in the user's environment. In the context of writing a package we will instead import that function for our use. The package structure ensures that the user has the package installed.

For more details, see http://r-pkgs.had.co.nz/namespace.html

Say you want to use the function `mle2` from the bbmle package.

Here are the steps to use the function within your package,

* Add the package to the list of `Imports` in the `DESCRIPTION` file. If it's possible that functionality has changed in the past for the function then specify a `>=` version number for the package. You can find the version you have installed in many ways. One way is to type `help(package = "bbmle")` within R.
* In the function Rogxyen documentation include `@importFrom bbmle mle2`. If there are multiple functions to import than list them as `@importFrom packagename function1 function2` etc.
* Call the function as you would normally, e.g., `mle2(x, ...)`

The above steps outline one of two preferred notations. Within ss3sim we also use the `::` notation to be explicit about what package a function comes from. E.g., `r4ss::SS_output` clearly tells readers of the code that the `SS_output` function comes from the r4ss package without readers having to navigate to the top of the code to read the roxygen documentation. This notation also requires that packages be listed in the `Imports` section of the `DESCRIPTION` file. We support either notation, but we have largely switched to this one as time goes on.

Occasionally your code might call so many functions from another package that you just want all the functions available. In that case use `@import bbmle` at the top. We do that sometimes with r4ss. But, much more commonly we should just import specific functions that we need because it saves time, which users appreciate, and makes the code more explicit.

