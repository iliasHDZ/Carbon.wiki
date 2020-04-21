# TextButton : [UIElement](UIElement)

A _TextButton_ is a button you can press.


## Properties

### _[Color](http://www.computercraft.info/wiki/Colors_(API))_ BackgroundColor
This is the color of the background box of the _TextButton_.

### _[Color](http://www.computercraft.info/wiki/Colors_(API))_ ClickBackgroundColor
This is the color of the background box of the _TextButton_ when it is pressed.

### _boolean_ Clicked  _[read-only]_
This returns `true` when the button is pressed, otherwise it returns `false`.

### _[Color](http://www.computercraft.info/wiki/Colors_(API))_ ClickTextColor
This is the color of the text of the _TextButton_ when it is pressed.

### _string_ Text
This is the text displayed on the _TextButton_.

### _[Color](http://www.computercraft.info/wiki/Colors_(API))_ TextColor
This is the color of the text of the _TextButton_.

## Events
(Events are used like so `object.Event(function() --[[code]] end)`)

### OnClick()
This event triggers whenever the button is pressed then release with in both
cases is the mouse on the _TextButton_.

### OnPress()
This event triggers whenever the _TextButton_ is pressed.
