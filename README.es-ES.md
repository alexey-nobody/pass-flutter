

<p align="center"><img src="https://docs-assets.developer.apple.com/published/c104c9bff0/841b02dd-b78c-4cad-8da4-700761d34e14.png" alt="Apple Wallet logo" width="20%"></p>

![Flutter GitHub Actions](https://github.com/alexeynobody/pass-flutter/workflows/Flutter%20GitHub%20Actions/badge.svg)
[![Pub Package](https://img.shields.io/pub/v/pass_flutter.svg)](https://pub.dartlang.org/packages/pass_flutter)

# pass-flutter
Una biblioteca de Flutter para trabajar con pases de Apple Wallet.

## Cómo usarlo

### Obtener un pase desde una URL y guardarlo en la memoria interna
```dart
import 'package:pass_flutter/pass_flutter.dart';

PassFile passFile = await Pass().saveFromUrl(url: 'https://link_to_pass/pass.pkpass');
```

### Obtener la lista de todos los pases guardados
```dart
import 'package:pass_flutter/pass_flutter.dart';

List<PassFile> passes = await Pass().getAllSaved();
```

### Obtener una vista previa desde una URL y guardarla
```dart
import 'package:pass_flutter/pass_flutter.dart';

PassFile passFile = await Pass().fetchPreviewFromUrl(url: 'https://link_to_pass/pass.pkpass');
passFile.save();
```

o eliminarla
```dart
import 'package:pass_flutter/pass_flutter.dart';

PassFile passFile = await Pass().fetchPreviewFromUrl(url: 'https://link_to_pass/pass.pkpass');
passFile.delete();
```

### Eliminar el archivo del pase de la memoria interna
```dart
import 'package:pass_flutter/pass_flutter.dart';

Pass pass = Pass();
PassFile passFile = await pass.saveFromUrl(url: 'https://link_to_pass/pass.pkpass');
await pass.delete(passFile);
```

O

```dart
passFile.delete();
```

## Contribuir

No dudes en bifurcar el proyecto, mejorarlo, enviar pull requests o reportar issues.
Estaré encantado de corregir los errores que encuentres o mejorar el paquete.

## Registro de cambios

Consulta el [Registro de cambios](https://github.com/alexeynobody/pass-flutter/blob/master/CHANGELOG.md) para obtener todas las notas de publicación.
