# Kotlin Style
## Baseline style guidelines
- Jetpack Compose framework development must follow the Kotlin Coding Conventions outlined at [Docs](https://kotlinlang.org/docs/reference/coding-conventions.html) as a baseline with the additional adjustments described below.

- Jetpack Compose Library and app development should also follow this same guideline.

<br>

## Singletons, constants, sealed class and enum class values
- Jetpack Compose framework, Library, App development must name deeply immutable constants following the permitted object declaration convention of PascalCase as documented [here](https://kotlinlang.org/docs/coding-conventions.html#property-names) as a replacement for any usage of CAPITALS_AND_UNDERSCORES. 

- Enum class values must also be named using PascalCase as documented in the same section.

### Do
```kotlin
const val DefaultKeyName = "__defaultKey"

val StructurallyEqual: ComparisonPolicy = StructurallyEqualsImpl(...)

object ReferenceEqual : ComparisonPolicy {
    // ...
}

sealed class LoadResult<T> {
    object Loading : LoadResult<Nothing>()
    class Done(val result: T) : LoadResult<T>()
    class Error(val cause: Throwable) : LoadResult<Nothing>()
}

enum class Status {
    Idle,
    Busy
}
```
### Don't
```kotlin
const val DEFAULT_KEY_NAME = "__defaultKey"

val STRUCTURALLY_EQUAL: ComparisonPolicy = StructurallyEqualsImpl(...)

object ReferenceEqual : ComparisonPolicy {
    // ...
}

sealed class LoadResult<T> {
    object Loading : LoadResult<Nothing>()
    class Done(val result: T) : LoadResult<T>()
    class Error(val cause: Throwable) : LoadResult<Nothing>()
}

enum class Status {
    IDLE,
    BUSY
}
```

<br><br>

# Compose baseline
This section outlines guideline for @Composable functions and APIs that build on the Compose runtime capabilities. These guidelines apply to all Compose runtime-based APIs, regardless of the managed tree type.

<br>

## 1. Naming Unit @Compoable functions as entities
- Jetpack Compose framework, Library, App development must name any function that returns Unit and bears the @Composable annotation using PascalCase, and the name must be that of a noun, not a verb or verb phrase, nor a nouned preposition, adjective or adverb.

- This guideline applies whether the function emits UI elements or not.

### Do
```kotlin
// This function is a descriptive PascalCased noun as a visual UI element
@Composable
fun FancyButton(text: String, onClick: () -> Unit) {

// This function is a descriptive PascalCased noun as a non-visual element
// with presence in the composition
@Composable
fun BackButtonHandler(onBackPressed: () -> Unit) {
```

### Don't 
```kotlin
// This function is a noun but is not PascalCased!
@Composable
fun fancyButton(text: String, onClick: () -> Unit) {

// This function is PascalCased but is not a noun!
@Composable
fun RenderFancyButton(text: String, onClick: () -> Unit) {

// This function is neither PascalCased nor a noun!
@Composable
fun drawProfileImage(image: ImageAsset) {
```

<br>

## 2. Naming @Composable functions that return values
- Jetpack Compose framework, Library development must follow the standard [Kotlin Coding Conventions for the naming of functions](https://kotlinlang.org/docs/coding-conventions.html#function-names) for any function annotated @Composable that returns a value other than Unit.

- Jetpack Compose framework, Library development must not use the factory function exemption in the Kotlin Coding Conventions for the naming of functions for naming any function annotated @Composable as a PascalCase type name matching the function's abstract return type.

### Do
```kotlin
// Returns a style based on the current CompositionLocal settings
// This function qualifies where its value comes from
@Composable
fun defaultStyle(): Style {
```

### Don't
```kotlin
// Returns a style based on the current CompositionLocal settings
// This function looks like it's constructing a context-free object!
@Composable
fun Style(): Style {
```

<br>

## Naming @Composable functions that remember {} the objects they return
- Jetpack Compose framework, Library, App development must prefix any @Composable factory function that internally remember {}s and returns a mutable object with the prefix remember.

### Do
```kotlin
// Returns a CoroutineScope that will be cancelled when this call
// leaves the composition
// This function is prefixed with remember to describe its behavior
@Composable
fun rememberCoroutineScope(): CoroutineScope {
```

### Don't
```kotlin
// Returns a CoroutineScope that will be cancelled when this call leaves
// the composition
// This function's name does not suggest automatic cancellation behavior!
@Composable
fun createCoroutineScope(): CoroutineScope {
```

<br>

## Naming CompositionLocals
- Jetpack Compose framework and Library development must not name CompositionLocal keys using "CompositionLocal" or "Local" as a noun suffix. CompositionLocal keys should bear a descriptive name based on their value.

- Jetpack Compose framework and Library development may use "Local" as a prefix for a CompositionLocal key name if no other, more descriptive name is suitable.

### Do
```kotlin
// "Local" is used here as an adjective, "Theme" is the noun.
val LocalTheme = staticCompositionLocalOf<Theme>()
```

### Don't
```kotlin
// "Local" is used here as a noun!
val ThemeLocal = staticCompositionLocalOf<Theme>()
```

<br>

## Stable types

