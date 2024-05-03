Magic numbers in programming refer to hard-coded values that appear directly in the source code, often without explanation. They should be avoided for several reasons:

1. Readability: Using magic numbers can make code less readable and understandable. When a number appears out of context, it's difficult for someone reading the code (including the original author, at a later time) to understand what the number represents or why it was used.
2. Maintainability: Code with magic numbers is harder to maintain because changes to these numbers can require alterations at multiple places within the codebase. This increases the risk of errors, especially if the developer forgets to update all occurrences of the number.
3. Error-Prone: Hard-coded numbers often lead to mistakes because their significance can be easily overlooked or misunderstood by someone unfamiliar with the project. This can result in bugs that are hard to trace and fix.

4. Flexibility: Code that relies on magic numbers lacks flexibility. If the underlying assumptions or requirements change, the presence of these fixed numbers can make it difficult to adapt the code. For instance, a value that works for a specific case might not be suitable if the requirements expand or shift.

To improve code quality, it's recommended to replace magic numbers with named constants. This practice enhances clarity by giving the numbers descriptive names, which makes the code easier to understand and modify. It also centralizes the management of these values, reducing the risk of inconsistency and errors.

**BAD:**

```
bool canFileBeDeleted(File file) {
    final now = DateTime.now();
    return file.createdAt - (now.millisecondsSinceEpoch / 1000) > 31536000;
}
```

**GOOD:**

```
bool canFileBeDeleted(File file) {
    const secondsInAYear = 31536000;
    final now = DateTime.now();
    final secondsSinceEpoch = now.millisecondsSinceEpoch / 1000;

    final isFileOlderThanAYear = file.createdAt - secondsSinceEpoch > secondsInAYear;

    return isFileOlderThanAYear;
}
```

