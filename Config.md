## Create a font
For create a font usable with texts drawing function, put an element in the list called `fonts`. Any element must have a name : for calling and a config : for size, weight and more. See [gmod font wiki](https://wiki.facepunch.com/gmod/Structures/FontData) for the config. Here, mandatories parameters. For load them call `LoadFont()` function only in client.  
_Tip for name : `name = [Your project initials][Font size]`._  
Example :
```lua
{name = "DL25", config = {font = "Arial", size = 25}}
```
## Add a color
For add a color usable in color parameter of functions, put an element in the list called `colors`. Any element must have a name, for calling and a red, green, blue, alpha value.
Example :
```lua
{name = "white", r = 255, g = 255, b = 255, a = 255}
```