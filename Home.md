Welcome to the wiki! This driver is a replica of [original one](https://github.com/waveshareteam/e-Paper/blob/master/Arduino/epd2in13_V4/epd2in13_V4.cpp) by Waveshare, so a lot of commands are identical.

# How to init

For that, you'll need to import `machine`, import this driver, initialize SPI and display class.

Here is a piece of code that does that:
```
import machine
from drivers.epd import EPD  # this driver, adjust for your filesystem

# Initialize SPI
# Adjust pin numbers for your wiring (i used raspberry pi pico)
spi = machine.SPI(1, baudrate=2000000, polarity=0, phase=0, sck=machine.Pin(10), mosi=machine.Pin(11))
# Initialize display instance
epd = EPD(spi, cs_pin=9, dc_pin=8, rst_pin=12, busy_pin=13)
epd.init()
```

# Working with framebuffer

**NOTE: This saves the shapes in memory of controller. Making them show up on the screen will be covered later.**

**Since the display only supports 2 colors, they are defined as 0x00 for black and 0xff for white**


To access framebuffer, use `epd.fbuf`. This is a separate class that handles drawing lines, polygons, text and individual pixels.

This is example of displaying a polygon:
```
# this command will display a black filled triangle
epd.fbuf.draw_polygon(point_list=[[0, 0], [25, 200], [0, 225]], color=0x00, fill=True)
# using fill significantly slows down drawing on pico; if you need to use it often get a more powerful board
```

Line example:
```
# display a blck line across entire screen
epd.fbuf.draw_line(0, 0, 122, 250, 0x00)
```

Text:
```
epd.fbuf.draw_text(x=110, y=5, text="example", size=4, color=0x00, fill=True, rotate=90)
# puts the word "example" at position (110; 5), scales it up 4 times, fills it with black color and rotates it 90 degrees clockwise
```

And an individual pixel:
```
epd.draw_pixel(10, 10, 0x00)
# makes a pixel at (10; 10) black
```

# Displaying the image

There is a bit of a dilemma - official Waveshare driver provides 3 possible variants about how to display the image, so we'll cover all of them. You can combine these methods with no issues.

### Fast method

This method updates the entire screen with a bit of flickering, optimal if you need a quality image. To use it, execute this:
```
epd.init_fast()
epd.Clear(0xff)  # clears the display (sets all pixels to white)
epd.display_fast()  # display should flick a few times and stop with the image displayed
```

### Partial method

This one draws the image without flickering but image quality is low. It's recomended to run a fast(or regular) display function once in a while. This one works with like this:
```
epd.init_part()
epd.ClearPart()       # sometimes leaves ghost pixels (remove this line if using with other display methods)
epd.displayPartial()  # also does not fill pixels completely black/white
```
You may say that this is not a real partial update, because it updates the whole screen. You're partially right, but this still does display only new changes as smooth and fast as possible. For more info ask ChatGPT.

### Regular method

This one is almost identical to fast one, so you can probably go with it one instead of this. But here is an example:
```
epd.init()       # from my experience, it's the same as epd.init_fast()
epd.Clear(0xff)  # same as in fast
epd.display()    # a bit more flickering then in fast one
```

# Misc

There are more functions in driver, such as:
- `scale_polygon(polygon, scale)`: scales polygon `scale` times (works only on polygons that have top left corner at (0; 0))
- `move_polygon(polygon, delta_x, delta_y)`: moves polygon by `delta_x` and `delta_y`, used to move rotated and scaled polygons
- `rotate_polygon(polygon, angle)`: rotates polygon around its (0; 0) `angle` degrees clockwise

That's it! Good luck on your project!