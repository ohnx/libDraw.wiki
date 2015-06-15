libDraw Documentation
-----------------
##New types added
 - `point` - have an x value and a y value (unsigned int)
 - `color` - have a red, green and blue (unsigned char)
 - `image` - have a height, width and array of colors.

##Functions

**Main functions:**
 - `point toPoint(unsigned int x, unsigned int y)` - converts from x and y value to point
 - `color toColor(unsigned char red, unsigned char green, unsigned char blue)` - converts from RGB values to color struct
 - `int init_libDraw()` - Initialize libDraw. Returns 1 if video mode is not enabled, and 0 if everything works out fine. **You must run this prior to using any of the other functions, or they will *not* work!**
 - `clear_screen()` - Clears the screen
 - `clear_buffer()` - Clears the video buffer
 - `flush_buffer()` - Flush the video buffer to the screen
 - `put_pixel(unsigned int x, unsigned int y, color c)` - Draws a pixel at the location x,y with the color c
 - `get_pixel(unsigned int x, unsigned int y)` - Gets the color of the pixel at x,y
 - `draw_line(point p1, point p2, color c)` - Draws a line from p1 to p2 with color c
 - `draw_frect(point p, unsigned int l, unsigned int w, color c)` - Draws a filled rectangle starting at point p and going l out on the x axis and w out on the y axis with color c
 - `draw_fcircle(point center, int radius, color c)` - Draws a filled circle at point center with specified radius and color c
 - `draw_polygon(color c, unsigned int thickness, int points, ...)` - Takes a color, thickness of line and the number of points. Afterwards, just pass it all of the points. It will draw a polygon with all those points. Be sure to specify the correct number of points.
 - `draw_text(char* text, int length, point start, int size, color c)` - Draws text of the specified length with the upper left corner specified with the size and color specified.
 - `draw_char(char to, point where, int size, color c)` - Puts a character at the location with the size and color specified
 - `draw_schar(char to, point where, color c)` - Puts a character at the location with the character specified. It uses the size 1.


##Variables
 - `float libDraw_text_character_spacing` - Character spacing (between each character when printing text). Defaults to 1.2, but you can change it to whatever value floats your boat.
 - `unsigned long VideoX` - Size of the screen on the X axis
 - `unsigned long VideoY` - Size of the screen on the Y axis
 - `unsigned long VideoBBP` - BBP of the screen (color resolution)
 - `unsigned long VideoMemSize` - Video memory size, I don't even know why you would want to play with it, but it exists. **mainly used internally, it is not recommended you play with this unless you know what you're doing!**
 - `char* VideoMemory` - Video memory, **mainly used internally, it is not recommended you play with this unless you know what you're doing!**
 - `char* VideoBuffer` - Video memory buffer, **mainly used internally, it is not recommended you play with this unless you know what you're doing!**

##Colo*u*rs
There are some built-in colours in libDraw.

Here is a list of them, followed by its corresponding RGB value:
 - red - RGB values 255, 0, 0
 - orange - RGB values 255, 140, 0
 - yellow - RGB values 255, 255, 0
 - limegreen - RGB values 50, 205, 0
 - brightgreen - RGB values 0, 255, 0
 - blue - RGB values 0, 0, 255
 - dodgerblue - RGB values 30, 144, 255
 - indigo - RGB values 199, 21, 133
 - violet - RGB values 75, 0, 130
 - aqua - RGB values 0, 200, 200
 - black - RGB values 0, 0, 0
 - white - RGB values 255, 255, 255
 - brown - RGB values 139, 69, 19
 - cyan - RGB values 0, 139, 139
 - gold - RGB values 255, 215, 0
 - crimson - RGB values 220, 20, 60
 - pink - RGB values 255, 205, 180
 - purple - RGB values 153, 50, 204