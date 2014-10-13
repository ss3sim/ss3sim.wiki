For functions that call other packages please use the following protocol:
* Add the package to the list of Imports in the DESCRIPTION file;
* In the function documentation include ```@importFrom packagename functionname functionname```;
* Call the function as you would if you had included ```library(packagename)``` within your code.