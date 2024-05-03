Here are some clean code principles, which should be retained to ensure that the code is maintainable and easy to review.

Code is clean if it can be understood easily – by everyone on the team. Clean code can be read and enhanced by a developer other than its original author. With understandability comes readability, changeability, extensibility and maintainability.

## General rules
1. Keep it simple, stupid (KISS). Simpler is always better. Reduce complexity as much as possible.
2. Don't repeat yourself ([DRY](Don't-repeat-yourself)).
3. Follow standard conventions.
4. [Boy scout rule](Boy-Scout-Rule). Leave the campground cleaner than you found it.
5. Always find the root cause. Always look for the root cause of a problem.

## Understandability tips
1. Be consistent. If you do something a certain way, do all similar things in the same way.
2. Use explanatory variables.

## Names rules
1. Choose descriptive and unambiguous [names](Naming-variables).
2. Make meaningful distinction.
3. Use pronounceable names.
4. Use searchable names.
5. Replace [magic numbers](Magic-numbers) with named constants.
6. Avoid encodings. Don't append prefixes or type information.

## Functions rules
1. Small.
2. Do one thing.
3. Use descriptive names.
4. Prefer fewer arguments.
5. Don't use flag arguments. Split method into several independent methods that can be called from the client without the [flag](Flag-argument).

## Comments rules
1. Always try to explain yourself in code.
2. Don't be redundant.
3. Don't add obvious noise.
4. Don't comment out code. Just remove.

## Source code structure
1. Related code should appear vertically dense.
2. Dependent functions should be close.
3. Similar functions should be close.