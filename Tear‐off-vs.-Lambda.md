In Dart, both tear-offs and lambda functions (anonymous functions) serve the purpose of passing a function as an argument to another function. However, they have some subtle differences in how they work and their performance implications.

## Definitions

- **Tear-off**: This refers to directly using the name of a function without calling it. In your example, print is a tear-off. This directly refers to the existing print function.
- **Lambda**: This is an anonymous function that you define on the spot. In your example, (number) => print(number) is a lambda that takes one argument and passes it to print.


## Performance Differences

1. Memory Allocation:
- Lambda: Every time you define a lambda, Dart creates a new function object. This means that using a lambda could lead to slightly more memory usage if the function is defined within a loop or called multiple times, as each instance is a distinct object.
- Tear-off: Using a tear-off refers to an existing function directly. No new function objects are created, which can be more memory efficient, especially in loops or repeated calls.

2. Execution Overhead:
- Lambda: There may be a slight additional overhead because of creating a new closure each time, particularly if the lambda captures variables from its surrounding scope (not much of an issue in your specific example since it captures nothing).
- Tear-off: It is generally more efficient since it is just a reference to an existing function, without any additional closure scope or object creation overhead.

3. Readability and Maintainability:
- Lambdas can be more readable when the operations are complex or when using variables from the surrounding context.
- Tear-offs are cleaner and more succinct when directly passing a function without any modifications or additional context.

## Examples

BAD:

```
final numbers = [1, 2, 3, 4, 5];
number.forEach((number) => print(number));
```

GOOD:

```
final numbers = [1, 2, 3, 4, 5];
number.forEach(print);
```

BAD:

```
class MyButton extends StatelessWidget {
  final VoidCallback onPressed;

  const MyButton({
    super.key,
    required this.onPressed,
  });

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: () => onPressed(), // <--- Lambda
      child: const Text('Click me!'),
    );
  }
}
```

GOOD:

```
class MyButton extends StatelessWidget {
  final VoidCallback onPressed;

  const MyButton({
    super.key,
    required this.onPressed,
  });

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: onPressed, // <--- Tear-off
      child: const Text('Click me!'),
    );
  }
}
```
