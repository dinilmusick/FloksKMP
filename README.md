# FloksKMP

Reusable UI Component Blocks (`Floks`) for **Kotlin Multiplatform** (Android / JVM & iOS) in the **ULTRST Armada** ecosystem.

## Targets
- `jvm()` (Android / JVM compatible)
- `iosArm64()`, `iosSimulatorArm64()`, `iosX64()`

## Responsibilities
- Shared `FloksStatusBadgeModel` & `FloksButtonModel`
- Shared `LuthAuthGateModel`
- Shared `RichMessageSanitizer` & `RichMessageBlock`
- Shared `AppUpdateBannerModel`

## Build & Test
```bash
gradle jvmTest --no-daemon
```
