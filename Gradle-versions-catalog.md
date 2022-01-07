# The issue
For a simple Android project, we usually have two Gradle files named build.gradle.kts. One is for the whole project and the other is for the app module. For the project Gradle file, we will define some configuration for the whole project, 

`// Top-level build file where you can add configuration options common to all sub-projects/modules.`

And for the module Gradle file, we will add the third-party SDK dependencies. 

It's all right that we keep the Gradle files as they are for small projects. But if we have multiple modules for one project, it's hard to manage. Imagine that we have 10 modules, and every one need to depend on Jetpack Compose, so we have to add the Compose dependencies in each module Gradle file.

```
    // Compose
    val composeVersion = "1.1.0-beta03"
    val composeMaterial3Version = "1.0.0-alpha02"
    implementation("androidx.compose.ui:ui:$composeVersion")
    implementation("androidx.compose.material:material:$composeVersion")
    implementation("androidx.compose.material:material-icons-extended:$composeVersion")
    implementation("androidx.compose.material3:material3:$composeMaterial3Version")
    implementation("androidx.compose.ui:ui-tooling:$composeVersion")
    implementation("androidx.navigation:navigation-compose:2.4.0-beta02")
    implementation("androidx.compose.runtime:runtime-livedata:$composeVersion")
    androidTestImplementation("androidx.compose.ui:ui-test-junit4:$composeVersion")
    debugImplementation("androidx.compose.ui:ui-test-manifest:$composeVersion")
```

And we need to keep all the compose version consistent in all modules, so be very careful when you try to upgrade the SDK.

# Solutions
This is not a new problem for Android development and we already have some solutions. We can use Gradle extra property or buildSrc to solve this problem.
https://handstandsam.com/2018/02/11/kotlin-buildsrc-for-better-gradle-dependency-management/

And now we have another option for this, **Gradle version catalog**.
https://docs.gradle.org/current/userguide/platforms.html#sub:version-catalog

### 1 Enable version catalog
Version catalog is an incubating feature, and it's off by default, we need to enable it, by adding 
`enableFeaturePreview("VERSION_CATALOGS")` in settings.gradle.kts

### 2 Add toml file
https://github.com/TinkZhang/ReadKeeper-Android/blob/develop/gradle/libs.versions.toml
It has 3 parts, versions, libraries and bundles. Versions and libraries are easy to understand, the interesting part is bundles, which add several libraries together, so we don't need to add several implementations in Gradle file.

### 3 Usage in module Gradle file
```
    implementation(libs.androidCore) // For one single library example
    implementation(libs.bundles.androidx.compose) // For bundle example
```

# Comparison to srcBuild solution

Pro: Version catalog only needs one new toml file, and it provides bundle feature so the Gradle file can be very concise. 

Con: It looks like version catalog doesn't have good IDE support at this moment, Android Studio cannot show the SDK version update suggestion. Hope it can be fixed in the future.