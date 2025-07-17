# Candy Store

A Flutter pet project — a small candy shop app built to practice Clean Architecture, the BLoC pattern, offline-first data flow, and native platform channels via Pigeon.

## Features

- **Product catalog** — list and details pages, offline-first repository backed by a Hive local cache and an HTTP remote source.
- **Cart** — add/remove items, live total, persisted in memory for the session.
- **Favorites** — stored natively on Android (Kotlin) and iOS (Swift) through a Pigeon-generated platform channel.
- **Checkout** — simple flow implemented with `Cubit`.

## Stack

- Flutter / Dart 3
- [flutter_bloc](https://pub.dev/packages/flutter_bloc) — state management
- [http](https://pub.dev/packages/http) — networking
- [hive](https://pub.dev/packages/hive) — local storage
- [pigeon](https://pub.dev/packages/pigeon) — type-safe platform channels
- [mockito](https://pub.dev/packages/mockito), [golden_toolkit](https://pub.dev/packages/golden_toolkit) — tests

## Project structure

Feature-first layout, each feature split into `data / domain / presentation`:

```
lib/
├── product/      # catalog: list, details, offline-first repository
├── cart/         # in-memory cart with BLoC
├── faves/        # favorites via Pigeon (native storage)
├── checkout/     # checkout flow on Cubit
├── common/       # shared models (e.g. DelayedResult)
└── examples/     # standalone snippets
```

## Getting started

```bash
flutter pub get
flutter run
```

### Regenerate Pigeon bindings

```bash
flutter pub run pigeon --input pigeon/local_storage_pigeon_api.dart
```

### Tests

```bash
flutter test                              # unit + widget
flutter test --update-goldens             # refresh golden snapshots
```
