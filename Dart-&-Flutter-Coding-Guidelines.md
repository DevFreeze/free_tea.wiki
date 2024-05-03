## General

- **Use `final` over `var`**: Dart provides several [advantages](Advantage-of-final-over-var) that are primarily related to enforcing immutability and improving code clarity
- **Trailing comma for formatting**: This helps the automatic formatter to insert an appropriate amount of line breaks for Flutter-style [code](Using-trailing-commas)
- **Separate logic from UI**: Screens, Widgets, Services, Providers, Utils, etc. all have their own [purpose](Logic-and-UI-separation)
- **No "Super"-widgets**: Don't create widgets that serve many multiple purposes at [once](Super-Widget)
- **No "Super"-files**: Don't create files with a lot of classes, to have it all "in one place". One file per class
- **Break down big files**: Files that exceed the limit of 300 lines should be considered for a break down into smaller files (classes, widgets, etc.)


## Widgets & UI

- **Use Stateless and Stateful Widgets Appropriately**: Stateless widgets are simpler and cost less in terms of performance because they do not require re-building when the app state changes. Use stateful widgets for parts of the UI that change dynamically.
- **Break Down Complex Widgets**: To keep the code manageable and clean, break down complex widgets into smaller, reusable components. This not only enhances readability but also makes debugging easier.
- **Reusable Widgets**: Create reusable widgets to avoid code duplication and maintain a consistent look throughout your app.
- **Optimize Performance**: Be cautious about the rebuilds of your widgets. Use const constructors where possible, and leverage tools like the Flutter performance view to identify and fix performance issues.
- [How to create reusable and performant widgets](Widgets)
- [How to use initState and dispose](Using-initState-and-dispose)


## Performance

- **Use const whenever possible**: const can be used for variables that should be compile-time [constants](Using-const)
- **Use tear-offs instead of lambdas**: Both serve the purpose of passing a function as an argument to another function, but there are some slight [differences](Tear‐off-vs.-Lambda)
- **Use classes over helper functions**: Widgets should only be returned via a constructor and not by a helper [function](Widgets-vs.-Helper-functions)

## pubspec.yaml

- [Package imports](Package-imports)
- [Asset imports](Asset-imports)