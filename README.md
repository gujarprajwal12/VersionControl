Here is your **final, clean, copy-paste-ready README.md** – formatted properly for GitHub.

---

# 📱 Android Base Project — Clean Architecture + Hilt + Room + Retrofit

A modern Android base project template following **Clean Architecture**, built with **Kotlin**, **Hilt**, **Room**, **Retrofit**, **Coroutines**, **ViewBinding**, and **Jetpack libraries**.
This serves as a reusable starter structure for any new Android application.

---

## 🚀 Features

* Clean Architecture Layered Structure
* Hilt for Dependency Injection
* Retrofit for API calls
* Room Database with **KSP**
* Kotlin Coroutines
* Navigation Component
* Coil Image Loading
* Encrypted Shared Preferences
* Timber Logging
* Latest AndroidX & Material Libraries
* Version Catalog (`libs.versions.toml`) support
* ViewBinding enabled

---

## 📦 Project Structure

```
app/
├── data/
│   ├── api/
│   ├── repository/
│   ├── local/
│   └── model/
├── domain/
│   ├── model/
│   ├── repository/
│   └── usecase/
└── presentation/
    ├── viewmodel/
    ├── ui/
    └── utils/
```

---

## ⚙️ libs.versions.toml Configuration

### ✅ Versions Section

```toml
[versions]
agp = "8.9.1"
kotlin = "2.0.21"
coreKtx = "1.15.0"
junit = "4.13.2"
junitVersion = "1.2.1"
espressoCore = "3.6.1"
appcompat = "1.7.0"
material = "1.12.0"
activity = "1.10.1"
constraintlayout = "2.2.1"
ksp = "2.1.20-1.0.32"

# Navigation Component
navigation-fragment-ktx = "2.7.4"
navigation-ui-ktx = "2.7.4"

# Room
room = "2.6.1"

# Coroutines
coroutines-core = "1.7.3"
coroutines-android = "1.7.3"

# Retrofit
retrofit = "2.9.0"
retrofit-gson = "2.9.0"
okhttp-logging = "4.10.0"

# Hilt
hilt-android = "2.44"
hilt-compiler = "2.44"

# Others
coil = "2.4.0"
timber = "5.0.1"
annotation = "1.6.0"
```

---

### ✅ Libraries Section

```toml
[libraries]
androidx-core-ktx = { group = "androidx.core", name = "core-ktx", version.ref = "coreKtx" }
androidx-appcompat = { group = "androidx.appcompat", name = "appcompat", version.ref = "appcompat" }
material = { group = "com.google.android.material", name = "material", version.ref = "material" }
androidx-activity = { group = "androidx.activity", name = "activity", version.ref = "activity" }
androidx-constraintlayout = { group = "androidx.constraintlayout", name = "constraintlayout", version.ref = "constraintlayout" }

# Room
room-runtime = { module = "androidx.room:room-runtime", version.ref = "room" }
room-ktx = { module = "androidx.room:room-ktx", version.ref = "room" }
room-compiler = { module = "androidx.room:room-compiler", version.ref = "room" }

# Coroutines
coroutines-core = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-core", version.ref = "coroutines-core" }
coroutines-android = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-android", version.ref = "coroutines-android" }

# Retrofit
retrofit = { module = "com.squareup.retrofit2:retrofit", version.ref = "retrofit" }
retrofit-gson = { module = "com.squareup.retrofit2:converter-gson", version.ref = "retrofit-gson" }
okhttp-logging = { module = "com.squareup.okhttp3:logging-interceptor", version.ref = "okhttp-logging" }

# Hilt
hilt-android = { module = "com.google.dagger:hilt-android", version.ref = "hilt-android" }
hilt-compiler = { module = "com.google.dagger:hilt-compiler", version.ref = "hilt-compiler" }

# Coil
coil = { module = "io.coil-kt:coil", version.ref = "coil" }

timber = { module = "com.jakewharton.timber:timber", version.ref = "timber" }
androidx-annotation = { group = "androidx.annotation", name = "annotation", version.ref = "annotation" }
```

---

## 🔌 Plugins

```toml
[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
```

---

## 🛠 app/build.gradle.kts Setup

### **Plugins**

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.ksp)
    kotlin("kapt")
    id("com.google.dagger.hilt.android")
}
```

---

### **Dependencies**

```kotlin
dependencies {

    // AndroidX
    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.appcompat)
    implementation(libs.material)

    // Coroutines
    implementation(libs.coroutines.core)
    implementation(libs.coroutines.android)

    // Retrofit
    implementation(libs.retrofit)
    implementation(libs.retrofit.gson)
    implementation(libs.okhttp.logging)

    // Room
    implementation(libs.room.runtime)
    implementation(libs.room.ktx)
    ksp(libs.room.compiler)

    // Hilt
    implementation(libs.hilt.android)
    kapt(libs.hilt.compiler)

    // Coil
    implementation(libs.coil)

    // Timber
    implementation(libs.timber)
}
```

---



## 🗂 Encrypted Shared Preferences (Optional)

```kotlin
implementation("androidx.security:security-crypto:1.1.0-alpha06")
```

---

## ▶️ How to Run

1. **Clone the repository**
2. **Open in Android Studio** (Ladybug or newer)
3. **Sync Gradle**
4. **Run the app** on emulator or physical device


