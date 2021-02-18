# Other

- [Other](#other)
  - [History](#history)
  - [Current path](#current-path)
  - [App Navigation key](#app-navigation-key)

## History

you can find and modify the navigation history with 'QR.history'.
*Note:* that doesn't effect the browser history.

## Current path

you can find the current path with 'QR.currentRoute.fullPath'.

## App Navigation key

If you need the app navigation key you can get it by

```dart

  Widget build(BuildContext context) {
    final router = QR.router(AppRoutes().routes);
    final navKey = router.key;
    return MaterialApp.router(
      routerDelegate: router,
      routeInformationParser: QR.routeParser(),
    );
  }

```
