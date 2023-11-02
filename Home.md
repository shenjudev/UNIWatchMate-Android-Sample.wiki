# UNIWatchMate
UNIWatchMate智能手表的接口框架，负责与手表设备通信等功能的封装，向上提供给App操作智能手表的相关接口，向下可以对接其他手表的SDK。

# 注意事项

Sample里面没有展示的功能，都是不可用状态

-------------------------------------------------------------------------------------------------------------------------

# 导入SDK

使用sdk必须引入的库

```
dependencies {
//Required
    implementation(name: 'lib-api-1.0.1', ext: 'aar')
    implementation(name: 'lib-interface-1.0.1', ext: 'aar')
    implementation(name: 'lib-sj-sdk-1.0.1', ext: 'aar')//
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