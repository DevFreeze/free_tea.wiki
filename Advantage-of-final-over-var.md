Using `final` instead of `var` in Dart provides several advantages that are primarily related to enforcing immutability and improving code clarity:

1. **Immutability**: When you declare a variable as final, it means that you can only set its value once, and it cannot be changed. This immutability is useful in many programming scenarios, particularly in multi-threaded environments where it ensures that once a variable is set, it cannot be altered, thus preventing concurrent modification issues and ensuring thread safety.
2. **Intent and Readability**: By using final, you make your code more readable and understandable to others (or yourself in the future). It signals that the value is meant to remain constant after its initial assignment. This helps prevent bugs that might arise from unintentionally modifying variables that are meant to be constant throughout the execution of the program.
3. **Compiler Optimizations**: Dart compilers can optimize performance better when they know certain data will not change after its initial assignment. Immutable data can be handled more efficiently in terms of memory use and execution speed.
4. **Code Maintenance and Safety**: Code that uses final is typically safer to maintain because it prevents accidental re-assignment of variables which can lead to hard-to-track bugs. It simplifies the mental overhead for a developer who reads the code because they don't have to follow through the entire lifecycle of a variable to see if and how its value changes.
5. **Support for Compile-Time Constants**: When combined with const, final can be used to define compile-time constants which are determined at the time of compilation. This can be particularly useful for defining configurations and settings that are known and fixed during compile time, leading to faster execution and reduced runtime overhead.
6. **Better Support for Functional Programming**: Since immutability is a key aspect of functional programming, using final helps in adopting a functional style within Dart, making your code potentially less prone to side effects and easier to reason about.

These advantages make final a useful keyword in Dart, especially in scenarios where stability, safety, and immutability are desired or required.

**BAD**:

```
void badMethod() {
  var label = 'Oh no! badMethod';
  print(label);
}
```


**GOOD**:

```
void goodMethod() {
  final label = 'Yeah! goodMethod';
  print(label);
}
```