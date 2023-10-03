# 1. Kotlin Style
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

# 2. Compose baseline
This section outlines guideline for @Composable functions and APIs that build on the Compose runtime capabilities. These guidelines apply to all Compose runtime-based APIs, regardless of the managed tree type.

<br>

## Naming Unit @Compoable functions as entities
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

## Naming @Composable functions that return values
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

## 3. Naming @Composable functions that remember {} the objects they return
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

## 4. Naming CompositionLocals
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

# 3. Stable types
- Jetpack Compose framework, Library, App development must ensure in custom implementations of .equals() for @Stable types that for any two references a and b of @Stable type T, a.equals(b) must always return the same value. This implies that any future changes to a must also be reflected in b and vice versa.

- Jetpack Compose framework, Library development should correctly annotate @Stable and @Immutable types that they expose as part of their public API.

- Jetpack Compose framework, Library development must not remove the @Stable or @Immutable annotation from a type if it was declared with one of these annotations in a previous stable release.

- Jetpack Compose framework, Library development must not add the @Stable or @Immutable annotation to an existing non-final type that was available in a previous stable release without this annotation.

<br>

## Emit XOR return a value
- @Compose functions should either emit content into the composition or return a value, but not both. If a composable should offer additional control surfaces to its caller, those control surfaces or callbacks should be provided as parameters to the composable function by the caller.

### Do
```kotlin
// Emits a text input field element that will call into the inputState
// interface object to request changes
@Composable
fun InputField(inputState: InputState) {
// ...

// Communicating with the input field is not order-dependent
val inputState = remember { InputState() }

Button("Clear input", onClick = { inputState.clear() })

InputField(inputState)
```

### Don't
```kotlin
// Emits a text input field element and returns an input value holder
@Composable
fun InputField(): UserInputState {
// ...

// Communicating with the InputField is made difficult
Button("Clear input", onClick = { TODO("???") })
val inputState = InputField()
```

<br>

