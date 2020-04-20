In this page you are going to learn how to add a basic UI element.

But before that, we are going to see how the hierarchy system works:

## Hierarchy System

First, you can make any object by doing the following:
(You don't need to add the following code.
It is just theoretical)

```lua
local myObject = c.new("ObjectName") -- This wil give an error since 'ObjectName' doesn't exist.
```
You can change its name by doing the following:
```lua
myObject.Name = "NewName"
```
Then you can put _myObject_ under _c.main_ by doing the following:
```lua
myObject.Parent = c.main
```
And now you can access _myObject_ from _c.main_ because _myObject_ is a child of _c.main_
```lua
myObject = c.main.myObject
```

To see more properties of object's. You can take a look at the documentation (coming soon).

Now onto Labels.

## Labels

Now UI positions and sizes is a bit different than what you think.

UI elements use _Uiv2_ (stands for User Interface Vector 2)

_Uiv2_ works almost exactly like the _UDim2_ from Roblox if you are familiar with that.

Here is a link to it: https://developer.roblox.com/en-us/api-reference/datatype/UDim2

But basically _Uiv2_ uses 4 input's than the 2 input's of a standard Vector2.

These are:  (number) XScale, (number) XOffset, (number) YScale, (number) YOffset

The offset's work like normal coordinates.

But the scale goes from 0 to 1 (or actually any number).

0 set's the position at the begin

1 set's the position at the end

0.5 set's the position in the middle

0.25 set's the position in the quarter of the way

etc.

And with the offset you can do some ajustments to put it in the location you want.

And for the size, it is exactly the same.

Okay let's actually make the label!

```lua
local myLabel = c.new("TextLabel") -- Creates a new TextLabel

myLabel.Name = "myLabel" -- Changes its name
myLabel.Size = Uiv2.new(0, 20, 0, 1) -- Makes the label 20 pixels wide and 1 pixel high.

myLabel.Position = Uiv2.new(0.5, -10, 0, 3) --[[ Sets the right-side of the label in the middle and then ajusts the
position to set the label is the exact middle (10 is half the size of the label) ]]

myLabel.Text = "This is my label!" -- This sets the actual text of the label.

myLabel.Parent = c.main --[[ And finally, to actually make it show up.
We put it under c.main]]
```

let's try it out:
![Final Result](https://imgur.com/HXT9P6y)

(I don't know if the image works...)

The label does show up but it doesn't fit with the background color.

That's because the label has it's own background color.

What we can do is remove this line from the previous page:
```lua
c.main.BackgroundColor = colors.blue
```

Let's see:
![Background Change](https://imgur.com/gyZZkAn)

Much better!

There we go! We have a working (well it is just a label) label.

In the next page, we are going to go over buttons!


