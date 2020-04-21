# TextLabel : [UIElement](UIElement)

A _TextLabel_ is text on the screen.

Code Example:
```lua
local myLabel = c.new("TextLabel") -- Creates new TextLabel

myLabel.Name = "myLabel" -- Gives it a name
myLabel.Position = Uiv2.new(0.5, -8, 0, 4) -- Puts it in the center
myLabel.Size = Uiv2.new(0, 16, 0, 1)

myLabel.Text = "Hello World!" -- Sets the display text

myLabel.Parent = c.main -- Sets the TextLabel under c.main
```

## Properties

### _[Color](http://www.computercraft.info/wiki/Colors_(API))_ BackgroundColor
This is the color of the background box of the _TextLabel_.

### _string_ Text
This is the on screen text.

### _[Color](http://www.computercraft.info/wiki/Colors_(API))_ TextColor
This is the color of the text of the _TextLabel_.