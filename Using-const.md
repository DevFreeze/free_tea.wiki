Use const for variables that should be compile-time constants. If the const variable is at the class level, it has to to be marked as static const. 

```
const bar = 1000000; // Unit of pressure (dynes/cm2)
const double atm = 1.01325 * bar; // Standard atmosphere
```

The const keyword isn't just for declaring constant variables. It can also be used to create constant values, as well as to declare constructors that create constant values. Any variable can have a constant value.

```
final bar = const [];
const baz = []; // Equivalent to 'const []'
```

An example on how to declare a constructor with the const keyword:

GOOD:

```
class Person {
   final String name;
   final int age;

   const Person(
      this.name,
      this.age,
   );
}
```

BAD:

```
class Person {
   String name;
   int age;

   Person(
      this.name,
      this.age,
   );
}
```