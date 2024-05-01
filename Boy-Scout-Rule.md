**"Leave the code cleaner than you found it."**

This rules apply to every file that is worked on:

* Format the code
* Check for code, which is commented out and remove it
* Check for hard-coded colors and replace them with colors from the theme colors
* Check for hard-coded strings and replace them with LocaleKeys variables
* Check for variables/functions/comments, which aren't in use anymore and delete them
* Check if a function returns a Widget. If so, a new separate Widget with the same code in a new file should be created
* Check for duplicated code. If duplicated code is found it should be moved into a place where it can be re-used.
