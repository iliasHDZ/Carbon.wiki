In this tutorial, I am going to show how to create you own Buttons!

First, you wil have to make one like so:
```lua
local myButton = c.new("TextButton") -- Creates button.
```
Then you want to change some properties:
```lua
myButton.Name = "myButton" -- Change its name
myButton.Position = Uiv2.new(0, 17, 0, 6) -- Sets the button kind of under the label
-- The size doesn't have to be set since it wil automatically be set
myButton.Text = "Click me!" -- Changes the text on the button

myButton.Parent = c.main -- Puts the button under c.main
```
And then to see if the button gets clicked. We'll use the _OnClick_ event:

```lua
myButton.OnClick(function()
    myLabel.Text = "You clicked it!" -- Changes the label's text whenever you click the button.
end)
```

And you are done!

![Working Button!](https://i.imgur.com/tbAzk0g.png)

There we go! We now have a working button!