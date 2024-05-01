A suitable description for a widget that has multiple purposes can be called a "Super-Widget".

Widgets and functions should normally provide only one functionality. A widget can be a screen, a button, a slider, a list tile, etc. A widget should never be more then one of these things, e.g. a list tile and a button at once.

An real-life example from a refactoring of an existing app is the following "Field" widget. This widget was a button, an info text and a list tile, depending on flags and parameters given to this widget.

**Before:**

```
import 'package:flutter/material.dart';

class Field extends StatelessWidget {
  /// Creates a [Field].
  const Field({
    required this.title,
    required this.isFieldEditable,
    this.applyBtnStyle = false,
    this.alignment = Alignment.centerLeft,
    this.value1,
    this.value2,
    this.color,
    super.key,
  });

  final String title;
  final bool isFieldEditable;
  final bool applyBtnStyle ;
  final String? value1;
  final String? value2;
  final Color? color;
  final Alignment alignment;

  @override
  Widget build(BuildContext context) {

    Container btnStyleText(){
      return Container(
        padding: const EdgeInsets.all(10),
        decoration: BoxDecoration(
          borderRadius: BorderRadius.circular(12),
          color: Theme.of(context).colorScheme.primary,
        ),
        child: Text(
          title,
          style: const TextStyle(
            color: Colors.white,
            fontWeight: FontWeight.w700,
          ),
        ),
      );
    }

    return Padding(
      padding: const EdgeInsets.only(top: 24.0, left: 24.0, right: 24.0),
      child: Row(
        children: [
          Expanded(
            child: Align(
              alignment: alignment,
              child: Column(
                children: [
                  Padding(
                    padding: const EdgeInsets.only(bottom: 8),
                    child: Align(
                      alignment: alignment,
                      child: applyBtnStyle ? btnStyleText() : Text(
                        title,
                        style: TextStyle(
                          fontSize: 16,
                          fontWeight: FontWeight.w700,
                          color: color ?? Theme.of(context).colorScheme.onBackground,
                        ),
                      ),
                    ),
                  ),
                  Align(
                    alignment: alignment,
                    child: value1 != null ? Text(value1!, style: const TextStyle(fontSize: 16)) : null,
                  ),
                  Align(
                    alignment: alignment,
                    child: value2 != null ? Text(value2!, style: const TextStyle(fontSize: 16)) : null,
                  ),
                ],
              ),
            ),
          ),
          isFieldEditable ? const Column(
            children: [
              Align(
                child: Icon( Icons.navigate_next, size: 32.0,),
              ),
            ],
          ) : const SizedBox(),
        ],
      ),
    );
  }
}
```

The purpose of this widget was not really clear, because of the multiple functions and the given name. Even the parameter names were not describing enough to give more context. The comment above the constructor was additionally only white noise and didn't provide meaningful information.

**After:**

```
import 'package:flutter/material.dart';

class InfoItem extends StatelessWidget {
  final String headline;
  final List<String> info;

  const InfoItem({
    super.key,
    required this.headline,
    required this.info,
  });

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.only(
        top: 24,
        left: 24,
        right: 24,
      ),
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Padding(
            padding: const EdgeInsets.only(bottom: 8),
            child: Text(
              headline,
              style: TextStyle(
                fontSize: 16,
                fontWeight: FontWeight.w700,
                color: Theme.of(context).colorScheme.onBackground,
              ),
            ),
          ),
          ...info.map(
            (text) => Text(
              text,
              style: const TextStyle(fontSize: 16),
            ),
          )
        ],
      ),
    );
  }
}
```


```
import 'package:easy_localization/easy_localization.dart';
import 'package:flutter/material.dart';

import '../../../../core/l10n/locale_keys.g.dart';

class NavigationListTile extends StatelessWidget {
  final String title;
  final VoidCallback onTap;

  const NavigationListTile({
    super.key,
    required this.title,
    required this.onTap,
  });

  @override
  Widget build(BuildContext context) {
    return Semantics(
      hint: LocaleKeys.accessibilityNewPage.tr(),
      child: ListTile(
        onTap: onTap,
        contentPadding: const EdgeInsets.symmetric(horizontal: 24),
        title: Text(
          title,
          style: TextStyle(
            fontSize: 16,
            fontWeight: FontWeight.w700,
            color: Theme.of(context).colorScheme.onBackground,
          ),
        ),
        trailing: Icon(
          Icons.navigate_next,
          size: 32,
          color: Theme.of(context).colorScheme.onBackground,
        ),
      ),
    );
  }
}
```


```
import 'package:flutter/material.dart';

class PrimaryButton extends StatelessWidget {
  final VoidCallback onPressed;
  final String title;

  const PrimaryButton({
    super.key,
    required this.onPressed,
    required this.title,
  });

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: onPressed,
      style: ElevatedButton.styleFrom(
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(12),
        ),
        padding: const EdgeInsets.all(10),
        textStyle: const TextStyle(
          color: Colors.white,
          fontWeight: FontWeight.w700,
          fontSize: 16,
        ),
      ),
      child: Text(title),
    );
  }
}
```

After the refactoring the purpose of each of the widgets is more clear. 

