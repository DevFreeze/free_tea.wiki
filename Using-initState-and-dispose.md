## When to call super.initState() and super.dispose()?

Start the initState with super.initState and end the dispose with super.dispose, to be on the easy and safe side when adding mixins to the State.

From the official Flutter documentation:

> "Implementations of this method should start with a call to the inherited method, as in [super.initState()](https://api.flutter.dev/flutter/widgets/State/initState.html)."

> "Implementations of this method should end with a call to the inherited method, as in [super.dispose()](https://api.flutter.dev/flutter/widgets/State/dispose.html)."

For detailed explanation, see: https://stackoverflow.com/a/58400324

**BAD**:

```
@override
void initState() {
  _incrementCounter();
  _animationController = AnimationController(
    vsync: this,
    duration: const Duration(seconds: 1),
  );
  super.initState();
}

@override
void dispose() {
  super.dispose();
  _animationController.dispose();
}
```

**GOOD**:

```
@override
void initState() {
  super.initState();
  _incrementCounter();
  _animationController = AnimationController(
    vsync: this,
    duration: const Duration(seconds: 1),
  ); 
}

@override
void dispose() {
  _animationController.dispose();
  super.dispose();
}
```