libDraw Documentation
-----------------
*It's such a simple thing, yet it's so well documented* ^.^
##New types added
 - `point` - have an x value and a y value (unsigned int)
 - `color` - have a red, green and blue (unsigned char)

##Functions

**The following functions are mainly used internally, but are still accessible to users:**
 - `double sqrt(double n)` - Square root
 - `double floor(double n)` - Floor function

**Main functions:**
 - `point toPoint(unsigned int x, unsigned int y)` - converts from x and y value to point
 - `color toColor(unsigned char red, unsigned char green, unsigned char blue)` - converts from RGB values to color struct
 - `int init_libDraw()` - Initialize libDraw. Returns 1 if video mode is not enabled, and 0 if everything works out fine. **You must run this prior to using any of the other functions, or they will *not* work!**
 - `clear_screen()` - Clears the screen
 - `clear_buffer()` - Clears the video buffer
 - `flush_buffer()` - Flush the video buffer to the screen
 - `put_pixel(unsigned int x, unsigned int y, color c)` - Draws a pixel at the location x,y with the color c
 - `draw_line(point p1, point p2, unsigned int thickness, color c)` - Draws a line with the specified thickness from p1 to p2 with color c
 - `draw_frect(point p, unsigned int l, unsigned int w, color c)` - Draws a filled rectangle starting at point p and going l out on the x axis and w out on the y axis with color c
 - `draw_circle(point center, int radius, color c)` - Draws a circle (not filled in!) at point center with specified radius and color c
 - `draw_fcircle(point center, int radius, color c)` - Draws a filled circle at point center with specified radius and color c
 - `void draw_polygon(color c, unsigned int thickness, int points, ...)` - Takes a color, thickness of line and the number of points. Afterwards, just pass it all of the points. It will draw a polygon with all those points. **Does not yet work properly!!**
 

##Variables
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

:smiley_cat: 