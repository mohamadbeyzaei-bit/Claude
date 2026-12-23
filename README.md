# Claude Android

A clean, native Android application built from scratch with Kotlin and Jetpack Compose.

## Principles

- This repository is the only write target for the new project.
- `Sarmayehyar-NEW` and `Sarmayehyar-Accuracy` are read-only design and behavior references; they are never modified.
- Native Android UI; no WebView or HTML application shell.
- Persian-first, RTL-aware, dark professional visual language inspired by the references, implemented independently.
- Build and tests are verified in CI before each subsequent implementation step.

## Technology baseline

- Kotlin
- Android Gradle Plugin
- Jetpack Compose + Material 3
- Java 17 toolchain
- JVM unit tests independent of network access

APK packaging is intentionally deferred during the initial engineering stages.
