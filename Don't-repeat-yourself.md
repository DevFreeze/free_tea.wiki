Duplication is considered a bad practice in programming because it makes the code harder to maintain. 
* If the same or similar piece of code is used in more than one place, that piece of code should be relocated to a separate function, widget, or screen.
* This rule applies to any piece of code, which exceeds 5 lines.

_To avoid duplication in the first place:_ **NEVER** just a whole file or function and make minor changes. Think about a useful separation and place for the function to be re-usable.

**BAD**:

```
import 'package:flutter/material.dart';

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: ListView(
          children: [
            Card(
              color: Colors.white,
              shape: const RoundedRectangleBorder(
                borderRadius: BorderRadius.all(
                  Radius.circular(10),
                ),
              ),
              child: ListTile(
                leading: Icon(Icons.add),
                title: Text('Add'),
                subtitle: Text('Add something'),
                onTap: () {
                  print('Add');
                },
              ),
            ),
            Card(
              color: Colors.white,
              shape: const RoundedRectangleBorder(
                borderRadius: BorderRadius.all(
                  Radius.circular(10),
                ),
              ),
              child: ListTile(
                leading: Icon(Icons.delete),
                title: Text('Delete'),
                subtitle: Text('Delete something'),
                onTap: () {
                  print('Delete');
                },
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

**GOOD**:

```
import 'package:flutter/material.dart';

class App extends StatelessWidget {
  const App({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: ListView(
          children: [
            CustomListTile(
              iconData: Icons.add,
              title: 'Add',
              subtitle: 'Add something',
              onTap: () {
                print('Add');
              },
            ),
            CustomListTile(
              iconData: Icons.delete,
              title: 'Delete',
              subtitle: 'Delete something',
              onTap: () {
                print('Delete');
              },
            ),
          ],
        ),
      ),
    );
  }
}

class CustomListTile extends StatelessWidget {
  final IconData iconData;
  final String title;
  final String subtitle;
  final VoidCallback onTap;

  const CustomListTile({
    Key? key,
    required this.iconData,
    required this.title,
    required this.subtitle,
    required this.onTap,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Card(
      color: Colors.white,
      shape: const RoundedRectangleBorder(
        borderRadius: BorderRadius.all(
          Radius.circular(10),
        ),
      ),
      child: ListTile(
        leading: Icon(iconData),
        title: Text(title),
        subtitle: Text(subtitle),
        onTap: onTap,
      ),
    );
  }
}
```
