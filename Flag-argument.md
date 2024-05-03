Flag arguments should be avoided, because they can cause confusion and are not as readable as functions with descriptive names.

**BAD:**

```
void swipe(bool isLeft) {
   if (isLeft) {
      print('swipe left');
      ...
   } else {
      print('swipe right');
      ...
   }
}
```


**GOOD:**

```
void swipeLeft() {
   print('swipe left');
   ...
}

void swipeRight() {
   print('swipe right');
   ...
}
```