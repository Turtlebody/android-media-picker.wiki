## Usage
Step 1: Declare and Initialize MediaPicker.

#### Java
```java
PickerConfig pickerConfig = new PickerConfig().setAllowMultiImages(false).setShowConfirmationDialog(true);
        
MediaPicker.with(this,Constants.FileTypes.FILE_TYPE_IMAGE)
        .setConfig(pickerConfig)
        .setFileMissingListener(new MediaPicker.MediaPickerImpl.OnMediaListener() {
            @Override
            public void onMissingFileWarning() {
                //trigger when some file are missing
            }
        })
        .onResult()
        .subscribe(new Observer<ArrayList<Uri>>() {
            @Override
            public void onSubscribe(Disposable d) { }

            @Override
            public void onNext(ArrayList<Uri> uris) {
                //uri: list of uri
            }

            @Override
            public void onError(Throwable e) { }

            @Override
            public void onComplete() { }
        });
```

#### Kotlin
```
val pickerConfig = PickerConfig().setAllowMultiImages(allowMultiple).setShowConfirmationDialog(true)
MediaPicker.with(this, fileType)
        .setConfig(pickerConfig)
        .setFileMissingListener(object : MediaPicker.MediaPickerImpl.OnMediaListener{
            override fun onMissingFileWarning() {
                Toast.makeText(this@ActivityHome,"some file is missing",Toast.LENGTH_LONG).show()
            }
        })
        .onResult()
        .subscribe({
            info { "success: $it" }
        },{
            info { "error: $it" }
        })
```

#### 1. PickerConfig:
It is use to set the configuration.
1. **.setAllowMultiImages(booleanValue)**: tells whether to select single file or multiple file.
2. **.setAllowMultiImages(booleanValue)**: tells whether to show confirmation dialog on selecting the file(only work in single file selection).

eg.
```
//Pick single file with confirmation dialog
PickerConfig pickerConfig = new PickerConfig().setAllowMultiImages(false).setShowConfirmationDialog(true);
```

#### 2. ExtraListener:
In Android many times the file not exist physically but may contain uri. Such file(uri) may produce error. So in our library we are filtering out invalid uri. So if end-developer wants to know if library filtered out uris, they can set ```.setFileMissingListener()```.

#### Java
```Java
.setFileMissingListener(new MediaPicker.MediaPickerImpl.OnMediaListener() {
    @Override
    public void onMissingFileWarning() {
        //trigger when some missing file are filtered out
    }
})
```
#### Kotlin
```
.setFileMissingListener(object : MediaPicker.MediaPickerImpl.OnMediaListener{
    override fun onMissingFileWarning() {
        //trigger when some missing file are filtered out
    }
})
```
#### 3. Media types:
It's a type of file user want to select.
1. **MEDIA_TYPE_IMAGE** : for picking image files
2. **MEDIA_TYPE_VIDEO** : for picking video files
3. **MEDIA_TYPE_AUDIO** : for picking audio files

