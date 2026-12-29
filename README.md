# Dynamic Image Provider

A Flutter widget that finds a website's favicon and shows it.

## Install

```yaml
dependencies:
  dynamic_image_provider:
    git: https://github.com/jasimameen/dynamic_image_provider.git
```

## Use

```dart
import 'package:dynamic_image_provider/dynamic_image_provider.dart';

DynamicImageBuilder.fromWebUrlFav(webUrl: 'https://flutter.dev')
```

With a fixed size:

```dart
const DynamicImageBuilder(path: 'https://flutter.dev', width: 32, height: 32)
```

It shows a spinner while it looks, and a default icon when the site has none.

## What comes next

This widget is the start of a small icon service you run at home or next to your own app, usable from any language.

One address always returns a picture:

1. An icon you pinned yourself, which nothing replaces
2. The best icon from the website
3. A clean letter mark, when there is nothing else

It will also work for private addresses on your network, and will not contact any outside icon service unless you allow it. The Flutter widget here keeps working as it is.

![Design of the icon service, with sample data](docs/design/icons.png)

*A design with sample data. It is not built yet.*

## License

[MIT](LICENSE)
