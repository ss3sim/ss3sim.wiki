The syntax in the Rbuildignore file was difficult for me to understand at first, I think because I have a windows-based background. Googling how to ignore directories in the file led to me [these instructions](https://stackoverflow.com/questions/42907528/ignore-all-files-of-a-given-type-with-rbuildignore), which were very helpful but I will explain them a bit more here.

Regular expressions are used to ignore **files** within the directory, e.g., to ignore all pdf files

```^.*\.pdf```

The carrot means the beginning of the character string. The dot means any character and the star means the previous repeated any number of times. Finally, the forward slash combined with a dot escapes the dot such that the file extension will actually be ignored.

To ignore a **directory**, e.g., everything, including subdirectories, in a folder called bin that is located in the folder inst

```
^inst/bin/.*$
```

The backslash is used to delineate between directories and the dot star combination ignores any combination of characters until the end of the string, which is denoted with the dollar sign.