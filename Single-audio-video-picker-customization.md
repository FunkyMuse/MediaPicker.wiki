# The single audio/video picker customization modifier

**Do note that singleImagePickerModifier and pickerModifier for video are the same lambda names

You'd be calling a picker using

```kotlin
    //single picker bottom sheet
    SingleImagePicker.bottomSheetPicker(context = this, singleImagePickerModifier = {}, onPickedImage = ::loadImage)

```

Where the singleImagePickerModifier = {} is a lambda that builds [SinglePickerModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/single/SinglePickerModifier.kt)

The [SinglePickerModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/single/SinglePickerModifier.kt) has 
```kotlin
   val closeButtonModifier: ImageButtonModifier = ImageButtonModifier(),
   val titleTextModifier: TitleTextModifier = TitleTextModifier(),
   var loadingIndicatorTint: Int? = null
```

So you have two options on how to customize the picker, it is really user preference, whether you choose to do one approach or the other it's up to you, do note that if you're using
[bottom sheet picker](https://github.com/CraZyLegenD/MediaPicker/blob/master/imagepicker/src/main/java/com/crazylegend/imagepicker/pickers/SingleImagePicker.kt#L39), modifying the close button has no effect, it's only visible if you're using [dialog picker](https://github.com/CraZyLegenD/MediaPicker/blob/master/imagepicker/src/main/java/com/crazylegend/imagepicker/pickers/SingleImagePicker.kt#L54) effectively you can use a [function](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/single/SinglePickerModifier.kt#L27) to set the loading indicator and the title only
```kotlin
   closeButtonModifier.apply {

   }

```
Option 1
```kotlin
    SingleVideoPicker.dialogPicker(context = this, pickerModifier = {
            loadingIndicatorTint = Color.RED // or use ContextCompat.getColor
            closeButtonModifier.apply {

            }
            titleTextModifier.apply {

            }
        }) { pickedModel ->

        }
```
Option 2 
```kotlin
SingleVideoPicker.dialogPicker(context = this, pickerModifier = {
            setupTitleOnly(loadingIndicatorColor = ContextCompat.getColor(this@MainActivity, R.color.colorPrimaryDark),
            imageText = {

            })
        }){ pickedModel ->

        }

```

imageText lambda receives the parameters of the [titleTextModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/TitleTextModifier.kt#L22)

You can find what params you can adjust for the [closeButtonModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/single/ImageButtonModifier.kt#L21) and what params you can adjust for the [titleTextModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/TitleTextModifier.kt#L22)

It's really important to restore the listeners state, so in your onRestoreInstanceState, you need to call
restore listener on the one you're using, if you're using SingleImagePicker then do it for that only or SingleVideoPicker, nothing will happen if you use both but it's just code clutter.
```kotlin
 override fun onRestoreInstanceState(savedInstanceState: Bundle) {
        super.onRestoreInstanceState(savedInstanceState)
        //images
        SingleImagePicker.restoreListener(this, ::loadImage)

        //videos
        SingleVideoPicker.restoreListener(this) { pickedVideoModel-> doSomethingWithPickedVideo(pickedVideoModel) }
    }
```