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

## License

[MIT](LICENSE)
