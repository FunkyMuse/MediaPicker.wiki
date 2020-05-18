# The single image/video picker customization modifier

You'd be calling a picker using

```kotlin
    //single picker as simple as
    SingleImagePicker.showPicker(context = this){ doSomethingWithTheImage(it) }
    SingleVideoPicker.showPicker(context = this){ doSomethingWithTheVideo(it) }

```

Where the pickerModifier = {} is a lambda that builds [BaseSinglePickerModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/base/BaseSinglePickerModifier.kt)

The [BaseSinglePickerModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/base/BaseSinglePickerModifier.kt) has 
```kotlin
    val titleTextModifier: TitleTextModifier = TitleTextModifier(),
    val viewHolderPlaceholderModifier: ImageModifier = ImageModifier(),
    val noContentTextModifier: TitleTextModifier = TitleTextModifier(),
    var loadingIndicatorTint: Int? = null
```

So you have two options on how to customize the picker, it is really user preference, whether you choose to do one approach or the other it's up to you, do note that if you're using

```kotlin
   titleTextModifier.apply {

   }

```

Use a lambda [function](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/base/BaseSinglePickerModifier.kt#L21)
```kotlin
   setupBaseModifier(
                    loadingIndicatorColor = ContextCompat.getColor(args),
                    titleTextModifications = {
                        textAlignment = TextView.TEXT_ALIGNMENT_VIEW_START
                        textStyle = TitleTextModifier.TextStyle.ITALIC
                        textColor = Color.BLACK
                        marginBottom = 30 // use dp or sp this is only for demonstration purposes
                        textPadding = 5 // use dp or sp this is only for demonstration purposes
                        textSize = 30f  // use sp this is only for demonstration purposes
                        textString = "Pick an audio"
                    },
                    placeHolderModifications = {
                        resID = R.drawable.ic_image
                    }
            )
```

Option 1
```kotlin
    SingleVideoPicker.dialogPicker(context = this, pickerModifier = {
            loadingIndicatorTint = Color.RED // or use ContextCompat.getColor
            titleTextModifier.apply {

            }
            noContentTextModifier.apply {

            }
        }) { pickedModel ->

        }
```
Option 2 
```kotlin
 SingleVideoPicker.showPicker(this, {
            setupBaseModifier(
                    loadingIndicatorColor = R.color.minusColor,
                    titleTextModifications = {
                        textAlignment = TextView.TEXT_ALIGNMENT_VIEW_START
                        textStyle = TitleTextModifier.TextStyle.ITALIC
                        textColor = Color.BLACK
                        marginBottom = 30 // use dp or sp this is only for demonstration purposes
                        textPadding = 5 // use dp or sp this is only for demonstration purposes
                        textSize = 30f  // use sp this is only for demonstration purposes
                        textString = "Pick a video"
                    },
                    placeHolderModifications = {
                        resID = R.drawable.ic_image
                    }
            )
        }, ::loadVideo)

```

**_titleTextModifier_** lambda receives the parameters of the [TitleTextModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/TitleTextModifier.kt#L22) and it serves to set the title of the dialog

**_viewHolderPlaceholderModifier_** lambda receives the parameters of the [ImageModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/single/ImageModifier.kt#L21) and it serves to a placeholder when loading the thumbnails for images/videos

**_noContentTextModifier_** lambda receives the parameters of the [TitleTextModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/TitleTextModifier.kt#L22) and it serves to show a text when there's no audio/videos on the device

**_loadingIndicatorTint_** receives a color, Color.X color or ContextCompat.getColor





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