Classes and helper methods, that return widgets, are basically doing the same thing, but they differ very much regarding performance, testability, accuracy and reusability. (See this video for a detailed explanation: https://www.youtube.com/watch?v=IOyq-eTRhvo)

In short:
* Prefer creating separate classes over functions for widgets.
* idgets should never be returned as a function. Functions are called every time, while constant classes are cached, resulting in improved performance.
* Separated widgets can easier be tested.

**BAD**:

```
import 'package:flutter/material.dart';

class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: Column(
          children: [
            _firstWidget(),
            _secondWidget(context, 'Also bad idea'),
          ],
        ),
      ),
    );
  }

  Widget _firstWidget() {
    return Expanded(
      child: Container(
        color: Colors.red,
        child: const Text(
          'Bad idea',
        ),
      ),
    );
  }

  Widget _secondWidget(BuildContext context, String text) {
    return SizedBox(
      height: 50,
      width: MediaQuery.of(context).size.width,
      child: Center(
        child: Text(text),
      ),
    );
  }
}
```

**GOOD**: 
_Note, that in this example, the const parameter can be added to MaterialApp, which further improves performance._

```
import 'package:flutter/material.dart';

class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: Scaffold(
        body: Column(
          children: [
            FirstWidget(),
            SecondWidget(
              text: 'Also good idea',
            ),
          ],
        ),
      ),
    );
  }
}

class FirstWidget extends StatelessWidget {
  const FirstWidget({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Expanded(
      child: Container(
        color: Colors.green,
        child: const Text(
          'Good idea',
        ),
      ),
    );
  }
}

class SecondWidget extends StatelessWidget {
  final String text;

  const SecondWidget({
    Key? key,
    required this.text,
  }) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return SizedBox(
      height: 50,
      width: MediaQuery.of(context).size.width,
      child: Center(
        child: Text(text),
      ),
    );
  }
}
```

