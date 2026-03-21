# Contributing to CircularImageView

This document describes the architecture, coding patterns, and standards for this repository. The AI PR reviewer reads this file — keep it accurate.

---

## Architecture

### Overview

CircularImageView is an Android library that provides a `CircularImageView` widget — a subclass of `AppCompatImageView` that renders images in a circular shape with optional border, gradient fill, and shadow support.

The repository is structured as a multi-module Gradle project:

```
CircularImageView/
├── circularimageview/          # Library module — the published AAR
│   └── src/main/               # Core CircularImageView implementation (Kotlin)
├── circularimageview-example/  # Demo/sample Android app
│   └── src/main/               # Example usage of the library
├── build.gradle                # Root Gradle build file
├── dependencies.gradle         # Shared dependency versions and library metadata
├── gradle.properties           # Gradle JVM/Android settings
└── settings.gradle             # Module declarations
```

### Library Module (`circularimageview`)

- Targets **Android API 14+**, compiled against **SDK 33**
- Written in **Kotlin** (`kotlin-stdlib`) with full Java interoperability
- Extends `AppCompatImageView` (`androidx.appcompat:appcompat`)
- Published to **Maven Central** as `com.mikhaellopez:circularimageview`

### Key Capabilities

| Feature | XML Attribute | Kotlin Property |
|---|---|---|
| Circle background colour | `app:civ_circle_color` | `circleColor` |
| Gradient fill | `app:civ_circle_color_start/end` | `circleColorStart/End` |
| Border toggle | `app:civ_border` | `borderWidth` |
| Border colour / gradient | `app:civ_border_color_start/end` | `borderColorStart/End` |
| Drop shadow | `app:civ_shadow` | `shadowEnable` |
| Shadow colour / radius | `app:civ_shadow_color/radius` | `shadowColor/Radius` |
| Shadow gravity | `app:civ_shadow_gravity` | `shadowGravity` |

### ScaleType Limitations

- Supported scale types: `FIT_CENTER`, `CENTER_INSIDE`, `CENTER_CROP`
- `adjustViewBounds` is not supported

---

## Coding Standards

### Adding or Changing a Feature

1. **Library module only** — make all functional changes in `circularimageview/src/main/`
2. **Expose both Kotlin properties and Java setter/getter methods** — the library must remain fully usable from Java
3. **Add the corresponding XML attribute** in `attrs.xml` for any new visual property
4. **Update the example app** (`circularimageview-example`) to demonstrate the new feature
5. **Bump `androidVersionName` and `androidVersionCode`** in `dependencies.gradle` for any public API or behaviour change

### Naming Conventions

| Artifact | Convention | Example |
|---|---|---|
| XML attributes | `civ_{property_name}` | `civ_border_color` |
| Kotlin properties | `camelCase` | `borderColor`, `shadowRadius` |
| Java setters | `set{Property}` | `setBorderColor(...)` |
| Enum entries (direction) | `UPPER_SNAKE_CASE` | `GradientDirection.TOP_TO_BOTTOM` |
| Enum entries (gravity) | `UPPER_SNAKE_CASE` | `ShadowGravity.CENTER` |

### Gradle & Dependencies

- All dependency versions are declared in `dependencies.gradle` — do not hardcode versions in module-level `build.gradle` files
- Keep `androidMinSdkVersion` at **14** unless there is an explicit requirement to raise it
- Do not introduce new runtime dependencies without strong justification — this is a lightweight UI library

### Language

- New code must be written in **Kotlin**
- Java interoperability must be preserved (use `@JvmOverloads`, `@JvmField`, `@JvmStatic` as appropriate)

---

## Pull Request Guidelines

- Target the `master` branch for all feature and fix PRs
- Every PR must build with **0 errors** (`./gradlew build`)
- Keep PRs focused — one concern per PR
- PR title should be imperative and concise (e.g., `Add inner border support`)
- The AI reviewer will APPROVE or REQUEST_CHANGES automatically. Address all `critical` and `warning` severity issues before requesting human review
