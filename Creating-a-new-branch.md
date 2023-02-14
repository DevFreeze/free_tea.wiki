Every issue should get its own branch. And every new branch should be created from the develop branch.
Issues with the label _includable_ don't necessarily need their own branch and can be included into other branches.

The naming convention should be represented with the following example.

Assuming an issue with the number #16 and the description "[FEAT] Make a fancy widget" exists.

The appropriate branch name will then be:

`feature/FT-16-fancy-widget`

(FT is just the abbreviation for FreeTea).


The prefixes can be:
* feature
* bug
* hotfix
* test

When two or three issues are very similar it is possible to create branches with multiple features included:

Then the prefixes will be:
* features
* bugs
* hotfixes
* tests

And a possible name could be:

`bugs/FT-123-145-bottom-overflows`