Creating animations for Slacky is super easy. The syntax for animations makes it simple to have multiline frames in your animations. To create an animation follow the style guide below:

*NOTE: Comments don't work in the animations, the following comments are just to help you out.*
```
0.1 # Frame interval (Can be ratelimited so 0.1 is usually the fastest. Works on seconds)
hello   # This is our first frame. Everything after the interval set and the first [f#] will be in the first frame.
[f#] # This marks where our frame ends
hello m
[f#]
hello ma
[f#]
hello max
[f#] # You must end your animation with a frame marking or it will not show the last frame.
``` 
