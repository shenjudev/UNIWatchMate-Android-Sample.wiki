# UNIWatchMate
The interface framework for UNIWatchMate smartwatches, responsible for encapsulating functions such as communication with watch devices. It provides relevant interfaces for App operations on smartwatches upwards, and can interface with other watches' SDK downwards.

# Precautions

Features not shown in the Sample are in an unavailable state.

-------------------------------------------------------------------------------------------------------------------------

# Import SDK

Libraries that must be included when using the SDK

```kotlin
dependencies {
//Required
    implementation(name: 'lib-api-1.0.3', ext: 'aar')
    implementation(name: 'lib-interface-1.0.3', ext: 'aar')
    implementation(name: 'lib-sj-sdk-1.0.3', ext: 'aar')//
    implementation(name: 'lib_jni_opencv_1.0.1_202310091127', ext: 'aar')
    
    implementation "androidx.core:core-ktx:$core_ktx_version"
    implementation "com.google.code.gson:gson:$gson_version"
    implementation "io.reactivex.rxjava3:rxjava:$rx_java_version"
    implementation "io.reactivex.rxjava3:rxandroid:$rx_android_version"
    implementation "com.polidea.rxandroidble3:rxandroidble:1.17.2"

    implementation "androidx.appcompat:appcompat:$appcompat_version"
    implementation "com.google.android.material:material:$material_version"
    implementation "com.guolindev.permissionx:permissionx:$permissionx_version"

}
//Required
```

Explanation of the imported AAR libraries
```kotlin
lib-interface-xxx: The interface layer library of the generic SDK, containing all functions' interfaces, data classes, etc.
lib-api-xxx: The API layer library of the generic SDK, implementing interfaces in lib-interface as well as functions like connecting, disconnecting, searching for devices, etc., and is exposed for external use.
lib-sj-sdk-xxx: The SDK for Shenju watches, specifically implementing various functions corresponding to the lib-interface interface layer.
lib_jni_opencv_1.0.1_202310091127: Used for camera control features during camera preview synchronization.
lib_toolkit_v1.0.0-alpha1: The UI library used in the Sample, not mandatory.

```