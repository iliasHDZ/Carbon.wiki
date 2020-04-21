Frames are boxes that holds other elements and is used or a better layout.
Making frames if very simple and straight forward:

```lua
local myFrame = c.new("Frame") -- Creates a new frame

myFrame.Name = "myFrame" -- Gives it a name

myFrame.Position = Uiv2.new(0, 2, 0, 2) -- Sets the position
myFrame.Size = Uiv2.new(0.5, 0, 0.5, 0) -- Makes the frame half the size of the screen
myFrame.BackgroundColor = colors.lightBlue -- Makes it light blue

myFrame.Parent = c.main -- Puts the frame under c.main

myButton.Parent = myFrame --[[ Puts both elements in ]]
myLabel.Parent = myFrame  --[[ the frame ]]
```
Let's try it out!

![Uh something...](https://i.imgur.com/IYX1LvI.png)

Hmm.. It doesn't look that good. We can change that:
```lua
myLabel.BackgroundColor = colors.lightBlue --[[ Changes the background color
of the label to fit the color of the frame]]
myButton.Position = Uiv2.new(0.5, -5, 0, 6)
```
![](https://i.imgur.com/zw66DgC.png)

Yes! That's better..

That's it for the frames. In the next tutorial, we are going to look into text boxes.