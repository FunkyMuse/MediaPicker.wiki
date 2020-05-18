# The multi audio picker customization modifier

You'd be calling a picker using

```kotlin
    //multi picker as simple as
    MultiVideoPicker.showPicker(context = this){ doSomethingWithTheImageList(it) }
```

Where the pickerModifier = {} is a lambda that builds [MultiAudioPickerModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/audiopicker/src/main/java/com/crazylegend/audiopicker/modifiers/MultiAudioPickerModifier.kt) that inherits all of the arguments from [BaseMultiPickerModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/base/BaseMultiPickerModifier.kt) except it has an additional viewHolderTitleTextModifier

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
    viewHolderTitleTextModifier: TitleTextModifier 
```

So you have two options on how to customize the picker, it is really user preference, whether you choose to do one approach or the other it's up to you, do note that if you're using

```kotlin
   titleTextModifier.apply {

   }

```

Use a lambda [function](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/base/BaseSinglePickerModifier.kt#L21)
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
                        textString = "Pick multiple audios"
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

      setupViewHolderTitleText {
                
            }
```

Option 1
```kotlin
     MultiAudioPicker.showPicker(this, {

            viewHolderTitleTextModifier.apply {

            }
            loadingIndicatorTint = Color.RED // or use ContextCompat.getColor
            titleTextModifier.apply {

            }
            noContentTextModifier.apply {

            }

        },::doSomethingWithAudioList)
```
Option 2 
```kotlin
MultiAudioPicker.showPicker(this, {
            setupViewHolderTitleText {
                textColor = ContextCompat.getColor(this@MainActivity, R.color.colorPrimaryDark)
                textStyle = TitleTextModifier.TextStyle.BOLD
                textPadding = 10 // use dp or sp this is only for demonstration purposes
            }
            setupBaseMultiPicker(
                    tintForLoadingProgressBar = ContextCompat.getColor(this@MainActivity, R.color.colorPrimaryDark),
                    gravityForSelectAndUnSelectIndicators = BaseMultiPickerModifier.Gravity.BOTTOM_LEFT,
                    titleModifications = {
                        textAlignment = TextView.TEXT_ALIGNMENT_VIEW_START
                        textStyle = TitleTextModifier.TextStyle.ITALIC
                        textColor = Color.BLACK
                        marginBottom = 30 // use dp or sp this is only for demonstration purposes
                        textPadding = 5 // use dp or sp this is only for demonstration purposes
                        textSize = 30f  // use sp this is only for demonstration purposes
                        textString = "Pick multiple songs"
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
                        resID = R.drawable.ic_album_second
                    }
            )
        }, ::doSomethingWithAudioList)

```

**_titleTextModifier_** lambda receives the parameters of the [TitleTextModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/TitleTextModifier.kt#L22) and it serves to set the title of the dialog

**_viewHolderPlaceholderModifier_** lambda receives the parameters of the [ImageModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/single/ImageModifier.kt#L21) and it serves to a placeholder when loading the thumbnails for audios

**_noContentTextModifier_** lambda receives the parameters of the [TitleTextModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/TitleTextModifier.kt#L22) and it serves to show a text when there's no audios on the device

**_loadingIndicatorTint_** receives a color, Color.X color or ContextCompat.getColor

_**doneButtonModifier**_ lambda receives the parameters of the [DoneButtonModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/multi/DoneButtonModifier.kt#L18) and it serves to customize the done button in the multi picker

_**selectIconModifier**_ lambda receives the parameters of the [SelectIconModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/multi/SelectIconModifier.kt#L19) and it serves to customize the icon/image when you select an audio

_**unSelectIconModifier**_ lambda receives the parameters of the [SelectIconModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/multi/SelectIconModifier.kt#L19) and it serves to customize the icon/image when you un-select an audio

**_indicatorsGravity_** receives a gravity one of [TOP_LEFT, TOP_RIGHT, BOTTOM_LEFT, BOTTOM_RIGHT](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/base/BaseMultiPickerModifier.kt#L34) the default is BOTTOM_RIGHT and sets the gravity for _**selectIconModifier**_ and _**unSelectIconModifier**_

**_viewHolderTitleTextModifier_** lambda receives the parameters of the [TitleTextModifier](https://github.com/CraZyLegenD/MediaPicker/blob/master/core/src/main/java/com/crazylegend/core/modifiers/TitleTextModifier.kt#L22) and it serves to show a title of the audio file


It's really important to restore the listeners state, so in your onRestoreInstanceState, you need to call
restore listener
```kotlin
 override fun onRestoreInstanceState(savedInstanceState: Bundle) {
        super.onRestoreInstanceState(savedInstanceState)
        //audios
        MultiAudioPicker.restoreListener(this, ::loadAudios)
    }
```