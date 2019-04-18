## Setup
Step 1: Add the dependency

```gradle
    dependencies {
        ...
        implementation 'com.greentoad.turtlebody:media-picker:1.0.2'
    }
```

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