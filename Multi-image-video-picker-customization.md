# The multi image/video picker customization modifier

You'd be calling a picker using

```kotlin
    //multi picker as simple as
    MultiImagePicker.showPicker(context = this){ doSomethingWithTheImageList(it) }
    MultiVideoPicker.showPicker(context = this){ doSomethingWithTheVideoList(it) }

```

Where the pickerModifier = {} is a lambda that builds [BaseMultiPickerModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/base/BaseMultiPickerModifier.kt)

The [BaseMultiPickerModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/base/BaseMultiPickerModifier.kt) has 
```kotlin
    doneButtonModifier: DoneButtonModifier
    titleTextModifier: TitleTextModifier
    selectIconModifier: SelectIconModifier
    unSelectedIconModifier: SelectIconModifier
    indicatorsGravity: Gravity
    viewHolderPlaceholderModifier: ImageModifier
    noContentTextModifier: TitleTextModifier
    loadingIndicatorTint: Int? 
```

So you have two options on how to customize the picker, it is really user preference, whether you choose to do one approach or the other it's up to you, do note that if you're using

```kotlin
   titleTextModifier.apply {

   }

```

Use a lambda [function](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/base/BaseMultiPickerModifier.kt#L38)
```kotlin
   setupBaseMultiPicker(
                    tintForLoadingProgressBar = ContextCompat.getColor(this@MainActivity, R.color.colorPrimaryDark),
                    gravityForSelectAndUnSelectIndicators = BaseMultiPickerModifier.Gravity.TOP_RIGHT,
                    titleModifications = {
                        textAlignment = TextView.TEXT_ALIGNMENT_CENTER
                        textStyle = TitleTextModifier.TextStyle.ITALIC
                        textColor = Color.BLACK
                        marginBottom = 30 // use dp or sp this is only for demonstration purposes
                        textPadding = 5 // use dp or sp this is only for demonstration purposes
                        textSize = 30f  // use sp this is only for demonstration purposes
                        textString = "Pick multiple videos"
                    },
                    selectIconModifications = {
                        resID = R.drawable.ic_checked
                        tint = Color.BLACK
                    },
                    unSelectIconModifications = {
                        resID = R.drawable.ic_unchecked
                        tint = Color.BLACK
                    },
                    viewHolderPlaceholderModifications = {
                        resID = R.drawable.ic_close
                    }
            )
```

Option 1
```kotlin
    MultiVideoPicker.dialogPicker(context = this, pickerModifier = {
            loadingIndicatorTint = Color.RED // or use ContextCompat.getColor
            titleTextModifier.apply {

            }
            noContentTextModifier.apply {

            }
        }) { videosList ->

        }
```
Option 2 
```kotlin
MultiVideoPicker.showPicker(this, {
            setupBaseMultiPicker(
                    tintForLoadingProgressBar = ContextCompat.getColor(this@MainActivity, R.color.colorPrimaryDark),
                    gravityForSelectAndUnSelectIndicators = BaseMultiPickerModifier.Gravity.TOP_RIGHT,
                    titleModifications = {
                        textAlignment = TextView.TEXT_ALIGNMENT_CENTER
                        textStyle = TitleTextModifier.TextStyle.ITALIC
                        textColor = Color.BLACK
                        marginBottom = 30 // use dp or sp this is only for demonstration purposes
                        textPadding = 5 // use dp or sp this is only for demonstration purposes
                        textSize = 30f  // use sp this is only for demonstration purposes
                        textString = "Pick multiple videos"
                    },
                    selectIconModifications = {
                        resID = R.drawable.ic_checked
                        tint = Color.BLACK
                    },
                    unSelectIconModifications = {
                        resID = R.drawable.ic_unchecked
                        tint = Color.BLACK
                    },
                    viewHolderPlaceholderModifications = {
                        resID = R.drawable.ic_close
                    }
            )
        }, ::doSomethingWithVideoList)

```

**_titleTextModifier_** lambda receives the parameters of the [TitleTextModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/TitleTextModifier.kt#L22) and it serves to set the title of the dialog

**_viewHolderPlaceholderModifier_** lambda receives the parameters of the [ImageModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/single/ImageModifier.kt#L21) and it serves to a placeholder when loading the thumbnails for images/videos

**_noContentTextModifier_** lambda receives the parameters of the [TitleTextModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/TitleTextModifier.kt#L22) and it serves to show a text when there's no images/videos on the device

**_loadingIndicatorTint_** receives a color, Color.X color or ContextCompat.getColor

_**doneButtonModifier**_ lambda receives the parameters of the [DoneButtonModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/multi/DoneButtonModifier.kt#L18) and it serves to customize the done button in the multi picker

_**selectIconModifier**_ lambda receives the parameters of the [SelectIconModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/multi/SelectIconModifier.kt#L19) and it serves to customize the icon/image when you select an image/video

_**unSelectIconModifier**_ lambda receives the parameters of the [SelectIconModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/multi/SelectIconModifier.kt#L19) and it serves to customize the icon/image when you un-select an image/video

**_indicatorsGravity_** receives a gravity one of [TOP_LEFT, TOP_RIGHT, BOTTOM_LEFT, BOTTOM_RIGHT](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/base/BaseMultiPickerModifier.kt#L34) the default is BOTTOM_RIGHT and sets the gravity for _**selectIconModifier**_ and _**unSelectIconModifier**_




It's really important to restore the listeners state, so in your onRestoreInstanceState, you need to call
restore listener on the one you're using, if you're using MultiImagePicker then do it for that only or MultiVideoPicker, nothing will happen if you use both but it's just code clutter.
```kotlin
 override fun onRestoreInstanceState(savedInstanceState: Bundle) {
        super.onRestoreInstanceState(savedInstanceState)
        //images
        MultiImagePicker.restoreListener(this, ::loadImages)

        //videos
        MultiVideoPicker.restoreListener(this) { pickedVideoModels-> doSomethingWithPickedVideosList(pickedVideoModels) }
    }
```