## Parameters
In all parameters of functions that require colors, you can use gmod's `Color()` function or the name of one of your colors. See [Add a color](https://github.com/Xibitol/DrawLib/wiki/Config#add-a-color).
Example :
```lua
DrawLib.Box(0, 0, 20, 20, Color(255, 255, 255, 255))
-- or
DrawLib.Box(0, 0, 20, 20, "white")
```  
## Color
This function return one of your color set in the config, `Color(color)`. `color` parameter correspond to the color name.  
## Box and Rounded box
They function draw a box, `Box(x, y, width, height, color)` or a rounded box, `RoundedBox(cornerRadius, x, y, width, height, color)`.  
## Box border and Rounded box border
They function draw a box with border, `BoxBorder(x, y, width, height, color, borderRadius, borderColor)` and draw a rounded box with border but alpha colors not working, `RoundedBoxBorder(cornerRadius, x, y, width, height, color, borderRadius, borderColor)`.  
## Outline box
They function draw a outline box, `OutlineBox(x, y, width, height, color, borderRadius)`.  
## Image and RotatedImage
They function draw an image, `Image(x, y, width, height, material, color)` or a image with rotation `ImageRotated(x, y, width, height, rotation, material, color)`.  
## Text functions
With they function, you can get a text size in function of the font `GetTextSize(text, font)` and draw a text `Text(text, font, x, y, color, xalign, yalign)`. See [gmod text align wiki](https://wiki.facepunch.com/gmod/Enums/TEXT_ALIGN) for xalign and yalign.
Example :
```lua
DrawLib.Text("Test", "DL25", 0, 0, "white", TEXT_ALIGN_CENTER, TEXT_ALIGN_LEFT)
```
You can also draw a text with different color, `Texts(x, y, xalign, yalign, texts)`. For example, you draw `DrawLib` with Draw in white and Lib in blue. The `texts` variable is a table. Elements of him table must have `text` : the text part you want to draw, `color` : the color of this part and `font` : the font of this part. All elements corresponds to the text you want to draw.
Example :
```lua
DrawLib.Texts(0, 0, TEXT_ALIGN_CENTER, TEXT_ALIGN_LEFT, {
    {text = "Draw", color = "white", font = "ZL25"},
    {text = "Lib", color = Color(0, 0, 255, 255), font = "ZL25"}
})
```