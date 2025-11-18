# 📱 Android Base Project — Clean Architecture + Hilt + Room + Retrofit

This Android base project provides a **modern, scalable, and production-ready architecture** built with:

* **Clean Architecture**
* **Kotlin**
* **Hilt (DI)**
* **Retrofit + OkHttp**
* **Room (KSP)**
* **Coroutines**
* **Navigation Component**
* **Glide & Coil (Image Loading)**
* **Timber Logging**
* **ViewBinding**
* **Version Catalog (`libs.versions.toml`)**
* **Safe Args**
* **Kotlin Parcelize**

Use this template to quickly start any Android project with the best modern practices.

---

## 🚀 Features

* Clean Architecture Layered Structure
* Hilt Dependency Injection
* Room Database using KSP
* Retrofit API Integration
* OkHttp Logging Interceptor
* Coroutine support
* Navigation Component with SafeArgs
* Coil & Glide Image Loader
* Timber Logging
* Kotlin Parcelize support
* Version Catalog for dependency management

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

# ⚙️ Version Catalog — `libs.versions.toml`

### ✅ Versions Section

```toml
[versions]
agp = "8.13.1"
kotlin = "2.2.21"
coreKtx = "1.17.0"
junit = "4.13.2"
junitVersion = "1.3.0"
espressoCore = "3.7.0"
appcompat = "1.7.1"
material = "1.13.0"
activity = "1.11.0"
constraintlayout = "2.2.1"
ksp = "2.2.10-2.0.2"
safeargs = "2.7.7"

# Navigation Component
navigation = "2.9.6"

# Room
room = "2.5.2"

# Coroutines
coroutines = "1.7.3"

# Retrofit / OkHttp
retrofit = "2.9.0"
okhttp = "4.10.0"

# Hilt
hilt = "2.51.1"

coil = "2.4.0"
glide = "5.0.5"
timber = "5.0.1"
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

# Navigation
androidx-navigation-fragment-ktx = { group = "androidx.navigation", name = "navigation-fragment-ktx", version.ref = "navigation" }
androidx-navigation-ui-ktx = { group = "androidx.navigation", name = "navigation-ui-ktx", version.ref = "navigation" }
androidx-navigation-runtime-ktx = { group = "androidx.navigation", name = "navigation-runtime-ktx", version.ref = "navigation" }

# Room
room-runtime = { module = "androidx.room:room-runtime", version.ref = "room" }
room-ktx = { module = "androidx.room:room-ktx", version.ref = "room" }
room-compiler = { module = "androidx.room:room-compiler", version.ref = "room" }

# Coroutines
coroutines-core = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-core", version.ref = "coroutines" }
coroutines-android = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-android", version.ref = "coroutines" }

# Retrofit
retrofit = { module = "com.squareup.retrofit2:retrofit", version.ref = "retrofit" }
retrofit-gson = { module = "com.squareup.retrofit2:converter-gson", version.ref = "retrofit" }
okhttp-logging = { module = "com.squareup.okhttp3:logging-interceptor", version.ref = "okhttp" }

# Hilt
hilt-android = { module = "com.google.dagger:hilt-android", version.ref = "hilt" }
hilt-compiler = { module = "com.google.dagger:hilt-compiler", version.ref = "hilt" }

# Timber
timber = { module = "com.jakewharton.timber:timber", version.ref = "timber" }

# Coil / Glide
coil = { module = "io.coil-kt:coil", version.ref = "coil" }
glide = { module = "com.github.bumptech.glide:glide", version.ref = "glide" }
glide-compiler = { module = "com.github.bumptech.glide:ksp", version.ref = "glide" }
```

---

## 🔌 Plugins

```toml
[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
hilt = { id = "com.google.dagger.hilt.android", version.ref = "hilt" }
safeargs = { id = "androidx.navigation.safeargs.kotlin", version.ref = "safeargs" }
```


# 🛠 app/build.gradle.kts

### Plugins

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.ksp)
    alias(libs.plugins.hilt)
    alias(libs.plugins.safeargs)
    id("kotlin-parcelize")
}
```

---

### Dependencies

```kotlin
dependencies {

     implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.appcompat)
    implementation(libs.material)
    implementation(libs.androidx.activity)
    implementation(libs.androidx.constraintlayout)
    testImplementation(libs.junit)
    androidTestImplementation(libs.androidx.junit)
    androidTestImplementation(libs.androidx.espresso.core)



    // Navigation Component
    implementation(libs.androidx.navigation.fragment.ktx)
    implementation(libs.androidx.navigation.ui.ktx)
    implementation(libs.androidx.navigation.runtime.ktx)

    // Room
    implementation(libs.room.runtime)
    implementation(libs.room.ktx)
    ksp(libs.room.compiler)

    // Coroutines
    implementation(libs.coroutines.core)
    implementation(libs.coroutines.android)

    // Retrofit / OkHttp
    implementation(libs.retrofit)
    implementation(libs.retrofit.gson)
    implementation(libs.okhttp.logging)

    // Hilt
    implementation(libs.hilt.android)
    ksp(libs.hilt.compiler)

    // Logging
    implementation(libs.timber)

    // Image Loading
    implementation(libs.coil)
    implementation(libs.glide)
}
```

---

# 🏗 Root build.gradle.kts

```kotlin
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.kotlin.android) apply false
    alias(libs.plugins.ksp) apply false
    alias(libs.plugins.hilt) apply false
    alias(libs.plugins.safeargs) apply false
}
```

---

# ▶️ How to Run

1. Clone repository
2. Open in Android Studio (Ladybug or newer)
3. Sync Gradle
4. Run the project



Just say **“Generate base architecture code”**.
