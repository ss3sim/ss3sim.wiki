In general, for code style consistency, we follow the style guide in [Advanced R](http://adv-r.had.co.nz/Style.html).

Use all lower case letters in function and argument names.

Use underscores to separate multiple words.

Use `.R` as a file extension for R files. (Yes there are some older files that use `.r`.)

Strive for short but meaningful function names. 

Try and follow existing function style when making arguments for common concepts (like SS3 input and output files).

Strive for [well formed Git commit messages](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html).

Work on anything major in a branch and then make a pull request. Tiny tweaks here and there are fine in the `master` branch if you're sure it won't break anything.

Do a `git fetch` `get rebase` before `git push` to keep a clean commit history unless you're sure no one has pushed any commits since your last `git pull`.