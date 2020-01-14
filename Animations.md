Creating animations for Slacky is super easy. The syntax for animations makes it simple to have multiline frames in your animations. Animations must be stored in the `animations/` folder and under in the `.txt` format. To create an animation follow the style guide below:

*NOTE: Comments don't work in the animations, the following comments are just to help you out.*
```
0.1 # Frame interval (Seconds)
hello   # This is our first frame. It will print hello
[f#] # This marks where our frame ends
hello m
[f#]
hello ma
[f#]
hello max
[f#] # You must end your animation with a frame marking
``` 

This will output an animation that looks like it's typing the name max after saying hello. You can make these much more advanced and use multiple lines. Anything in between the [f#] markings will be rendered as a frame.

To run an animation simply run:
```
~ani <animation name without .txt> <loop count>
```

Loop count is the number of times you want it to loop. Default is run one time.
