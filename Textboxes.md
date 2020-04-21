In this tutorial we are going to see how to make textboxes.
First we are going to make one like always:
```lua
local myTextbox = c.new("TextBox")
myTextbox.Name = "Input"
```
Then we are going to set the position and size:
```lua
myTextbox.Position = Uiv2.new(0.5, -10, 0, 8)
myTextbox.Size = Uiv2.new(0, 20, 0, 1)
```
Be sure to set the height always to 1.
Now to change the text inside of the box:
```lua
myTextbox.Text = "Input!"
```
And now we can set in under our frame:
```lua
myTextbox.Parent = myFrame
```
Let's try it out:

![](https://i.imgur.com/Qf9nlAr.png)

Good! It works. You can access it's contents by doing _myTextbox.Text_