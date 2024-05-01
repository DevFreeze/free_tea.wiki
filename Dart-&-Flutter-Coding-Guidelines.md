## Widgets & UI

- **Use Stateless and Stateful Widgets Appropriately**: Stateless widgets are simpler and cost less in terms of performance because they do not require re-building when the app state changes. Use stateful widgets for parts of the UI that change dynamically.
- **Break Down Complex Widgets**: To keep the code manageable and clean, break down complex widgets into smaller, reusable components. This not only enhances readability but also makes debugging easier.
- **Reusable Widgets**: Create reusable widgets to avoid code duplication and maintain a consistent look throughout your app.
- **Optimize Performance**: Be cautious about the rebuilds of your widgets. Use const constructors where possible, and leverage tools like the Flutter performance view to identify and fix performance issues.
- [How to create reusable and performant widgets](Widgets)