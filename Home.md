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

引入的aar库说明
```
lib-interface-1.0.1:通用SDK的接口层库，包含所有功能的接口，数据类、自定义错误等
lib-api-1.0.1: 通用SDK的api层库，实现了lib-interface里的接口以及连接、断开连接、搜索设备等功能，是对外暴露使用的
lib-sj-sdk-1.0.1: 绅聚手表的sdk，具体的实现了lib-interface接口层对应的各种功能
lib_jni_opencv_1.0.1_202310091127: 相机控制功能中传输蓝牙图片时使用
lib_toolkit_v1.0.0-alpha1: Sample里使用的Ui库，非必需

```