The basic idea is to always work in a branch and push those to the server where they can be merged.

First, update your files:

```git
git checkout master
git fetch origin
git rebase
```

Now create and checkout a branch for your edits:

```git
git checkout -b my-new-feature
```

Now edit and commit small incremental changes:

```git
git add <your files>
git commit -m "My changes"
```

When you're ready, push your changes to the server:

```git
git push origin my-new-feature
```

Now, go to the [GitHub ss3sim site](https://github.com/seananderson/ss3sim), find your branch, and click the green button "Compare and pull request".

Add a message summarizing your changes, if possible.

Then click the green button "Send pull request".

Now, to get back to the master branch, if you want:

```git
git checkout master
```

And to get back to your branch:

```git
git checkout my-new-feature
```

You can continue adding, committing, and pushing new changes on your branch before your branch gets merged.