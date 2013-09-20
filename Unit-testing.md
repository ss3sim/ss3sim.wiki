If you're writing test code, feel free to drop it to the unit test code folder. Just start a new
file in this folder:
https://github.com/seananderson/ss3sim/tree/master/inst/tests  
and make the filename start with `test-`.

Then (after installing the `testthat` package), you can just type `test()`
in the root package folder working directory and all the tests will
run. These get run every time the package is built or checked. Good
for making sure we don't break code down the road and good for proving
to reviewers that the package has been tested. The syntax is pretty
simple (follow the examples in the existing files). And/or see the
paper: http://journal.r-project.org/archive/2011-1/RJournal_2011-1_Wickham.pdf

This shouldn't create (much) more work. The idea is that you usually are testing your functions interactively in the console or via small test scripts. Just capture those tests as you write them and put them in the test folder for future use. If the code is well unit tested then we can edit the code with greater confidence that we won't break things without noticing.