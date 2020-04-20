To begin, we'll first have to download the release
by typing the following in the shell:

> wget https://raw.githubusercontent.com/iliasHDZ/Carbon/master/release/Carbon-v100.lua Carbon.lua

You can download it in any folder you want.

Then you want to make your program:

> edit myProgram.lua

To link Carbon, type the following before doing any code:

```lua
os.loadAPI("Carbon.lua") -- Or rather the path to Carbon, you get the point.

_G = Carbon.Initialize(_G)
```

Then add the update function. This function gets called everytime _os.pullEventRaw_ returns something.
What it returns gets added as argument in the update function:

```lua
c.update(function(e, p1, p2, p3)
    -- Some Code
    -- Note that e, p1, p2 and p3 are arguments returned by os.pullEventRaw
    if e == "char" then
        if p1 == "q" then -- testing if the user presses 'q'
            c.stop() -- c.stop closes the program automatically
        end
    end
end)
```

You can add a couple of other functions like:

_c.render_ that runs everytime after _c.update_.
Used to render stuff on top off the framework.

```lua
c.render(function()
    -- render stuff on top off the framework
end)
```

_c.exit_ that runs when the program gets closed

```lua
c.exit(function()
    print("Thanks for using my app ...")
end)
```

To begin, we are going to change the background color to whatever we want:

For that we use field _c.main_, which is kind of the root UI element and the background.

To change the background, we do this:
```lua
c.main.BackgroundColor = colors.blue -- or any color you want.
```

Then to top it off, we add:
```lua
c.run()
```

This starts the program.
NOTE: It is important to add _c.run()_ at the end of the program since everything after it won't run.

You can then try running your program.

And you get greeted by a blue screen (does not mean your Windows crashed or something).

Pressing _q_ wil close the program.

Perfect!

In the next tutorial I am going to show how to add text labels and buttons.