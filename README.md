# Flutter Feature Registry Preview

Technical showcase for a reusable Flutter/Dart feature registry.

[Get the commercial source kit on Gumroad](https://modulardevtools.gumroad.com/l/flutter-feature-registry-core)

## What this component provides

Flutter Feature Registry Core helps host applications register optional features and build navigation from the features that are currently enabled.

The package includes:

- Host-defined feature registration
- Stable feature identifiers
- Supported-surface declarations
- Dependency validation
- Deterministic feature ordering
- Optional UI builders
- Feature lifecycle callbacks
- Navigation contributions
- Explicit shutdown handling for previously started features

## Architecture

The source kit is organized around a small set of focused components.

| Component | Responsibility |
|---|---|
| `FeatureRegistry` | Stores and evaluates the host application's feature definitions |
| `FeatureDependencyValidator` | Checks required and always-on dependencies |
| `FeatureBootstrapCoordinator` | Coordinates feature startup and lifecycle callbacks |
| `FeatureNavigationChromeController` | Builds navigation contributions from enabled features |
| `FeatureLifecycleState` | Represents feature startup and shutdown state |

The host application supplies its own routes, permissions, persistence, configuration, and privacy rules.

## Dependency validation

A feature can declare required feature IDs and supported surfaces. The registry validates the selected configuration before the host application builds its feature navigation.

This helps identify invalid combinations such as a feature being enabled while one of its required dependencies is unavailable.

## Example behavior

The included demonstration app contains Home and Analytics features.

When Analytics is enabled, it appears in the feature navigation. When Analytics is disabled, it is removed from the navigation configuration.

The example is intentionally small so developers can inspect the integration pattern before adapting it to their own application.

## Verification reported for the source kit

The seller reported:

- Five passing core unit tests
- One passing example widget test
- Clean Flutter analysis for the core package
- Clean Flutter analysis for the example application
- A successful Chrome demonstration

Run the verification yourself in your environment:

```sh
flutter pub get
flutter analyze
flutter test

cd example
flutter pub get
flutter analyze
flutter test
flutter run -d chrome
