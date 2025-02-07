# DeviceFragment

### 获取设备媒体数量，返回为对象：WmDeviceMediaCountInfo（photo_num: Int, video_num: Int, record_num: Int, music_num: Int）
```kotlin
UNIWatchMate.getMediaCountInfo()
```

### 获取设备磁盘容量，返回为对象：WmDeviceSDInfo（remain_memory: kotlin.Long，total_memory: kotlin.Long）
```kotlin
UNIWatchMate.getDeviceSDInfo()
```
### 手机获取录像状态，返回 Boolean(true:开启状态，false:关闭状态）
```kotlin
UNIWatchMate.wmApps.appVideoPreview.getVideoPreviewShootState()
```
### 手机获取录音状态，返回 Boolean(true:开启状态，false:关闭状态）
```kotlin
UNIWatchMate.wmApps.appVideoPreview.getAudioState()
```
### 拍照 返回Int(成功不返回，失败返回：1:失败)
```kotlin
UNIWatchMate.wmApps.appVideoPreview.toggleVideoPreviewPicture()
```
设备通知拍照状态，返回：Int(0:失败，1：成功，2：忙)
```kotlin
UNIWatchMate.wmApps.appVideoPreview.observeCameraState
```
### 录像 手机发送Boolean(true:打开录像，false:关闭录像)，返回Int(成功不返回，失败返回：1:失败)
```kotlin
UNIWatchMate.wmApps.appVideoPreview.toggleVideoPreviewShoot(Boolean)
```
设备通知录像状态，返回：Int(0:失败，1：成功，2：忙)
```kotlin
UNIWatchMate.wmApps.appVideoPreview.observeVideoPreviewShootState
```
### 录音 手机发送Boolean(true:打开录音，false:关闭录音)，返回Int(成功不返回，失败返回：1:失败)
```kotlin
UNIWatchMate.wmApps.appVideoPreview.toggleAudio(Boolean)
```
设备通知录音状态，返回：Int(0:失败，1：成功，2：忙)
```kotlin
UNIWatchMate.wmApps.appVideoPreview.observeAudioState
```
# DevicePreviewFragment
### 手机预览 手机发送Boolean(true:打开预览，false:关闭预览)，返回Int(成功不返回，失败返回：1:失败)
```kotlin
UNIWatchMate.wmApps.appVideoPreview.toggleAudio(Boolean)
```
设备通知预览状态，返回：Int(0:失败，1：成功，2：忙)
```kotlin
UNIWatchMate.wmApps.appVideoPreview.observeVideoPreviewState
```
# AiChatFragment

### 设备通知发送对话数据，返回Boolean(true:开始，false:结束)
```kotlin
UNIWatchMate.wmApps.appAIAssistant.observeAssistantState
```
### 对话图片数据，返回ByteArray
```kotlin
UNIWatchMate.wmApps.appAIAssistant.observeVideoFrame
```
### 对话音频数据PCM（单声道，采样率：16000），返回ByteArray
```kotlin
 UNIWatchMate.wmApps.appAIAssistant.observeAudioData
```




