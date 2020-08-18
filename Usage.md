Welcome to the Mini-PiTFT-for-Raspberry-Pi wiki!
# 1.Hardware install
# 2.Python Installation of RGB Display Library
Once that's done, from your command line run the following commands:

`sudo pip3 install adafruit-circuitpython-rgb-display`
`sudo pip3 install --upgrade --force-reinstall spidev`
If your default Python is version 3 you may need to run 'pip' instead. Just make sure you aren't trying to use CircuitPython on Python 2.x, it isn't supported!

If that complains about pip3 not being installed, then run this first to install it:

`sudo apt-get install python3-pip`

## DejaVu TTF Font

ADAFRUIT PRODUCTS  RASPBERRY PI  LCDS & DISPLAYS / GRAPHIC TFTS  
Python Setup
M. LeBlanc-Williams
You can use this technique with any PiTFT, from the 240x135 mini PiTFT up to the 320x480. It isn't as fast as the kernel module support version but it'll work no matter what kernel/OS/version/etc and so is a lot less painful
Attaching
It's easy to use display breakouts with Python and the Adafruit CircuitPython RGB Display module.  This module allows you to easily write Python code to control the display.

Since the PiTFT comes preassembled, all you need to do is place it onto the GPIO pins.

Since there's dozens of Linux computers/boards you can use we will show wiring for Raspberry Pi. For other platforms, please visit the guide for CircuitPython on Linux to see whether your platform is supported. 

Connect the display as shown below to your Raspberry Pi.

Note this is not a kernel driver that will let you have the console appear on the TFT. However, this is handy when you can't install an fbtft driver, and want to use the TFT purely from 'user Python' code!
You can only use this technique with Linux/computer devices that have hardware SPI support, and not all single board computers have an SPI device so check before continuing
adafruit_products_4393-06.jpg
Setup
You'll need to install the Adafruit_Blinka library that provides the CircuitPython support in Python. This may also require enabling SPI on your platform and verifying you are running Python 3. Since each platform is a little different, and Linux changes often, please visit the CircuitPython on Linux guide to get your computer ready!

If you have already installed the kernel module, you will need to remove it by editing your /boot/config.txt file before proceeding.
Python Installation of RGB Display Library
Once that's done, from your command line run the following commands:

sudo pip3 install adafruit-circuitpython-rgb-display
sudo pip3 install --upgrade --force-reinstall spidev
If your default Python is version 3 you may need to run 'pip' instead. Just make sure you aren't trying to use CircuitPython on Python 2.x, it isn't supported!

If that complains about pip3 not being installed, then run this first to install it:

`sudo apt-get install python3-pip`
## DejaVu TTF Font
Raspberry Pi usually comes with the DejaVu font already installed, but in case it didn't, you can run the following to install it:

`sudo apt-get install ttf-dejavu`
# Python Stats Example
We can also display some stats about your Pi such as the IP address, resource usage, and even the CPU Temperature. Start by saving the code below as stats.py in your home directory on your Raspberry Pi.

## 1.14 Pi TFT
`# -*- coding: utf-8 -*-`

`import time`
`import subprocess`
`import digitalio`
`import board`
`from PIL import Image, ImageDraw, ImageFont`
`import adafruit_rgb_display.st7789 as st7789`


`# Configuration for CS and DC pins (these are FeatherWing defaults on M0/M4):`
`cs_pin = digitalio.DigitalInOut(board.CE0)`
`dc_pin = digitalio.DigitalInOut(board.D25)`
`reset_pin = None`

`# Config for display baudrate (default max is 24mhz):`
`BAUDRATE = 64000000`

`# Setup SPI bus using hardware SPI:`
`spi = board.SPI()`

`# Create the ST7789 display:`
`disp = st7789.ST7789(`
    `spi,`
    `cs=cs_pin,`
    `dc=dc_pin,`
    `rst=reset_pin,`
    `baudrate=BAUDRATE,`
    `width=135,`
    `height=240,`
    `x_offset=53,`
    `y_offset=40,`
`)`

`# Create blank image for drawing.`
`# Make sure to create image with mode 'RGB' for full color.`
`height = disp.width  # we swap height/width to rotate it to landscape!`
`width = disp.height`
`image = Image.new("RGB", (width, height))`
`rotation = 90`

`# Get drawing object to draw on image.`
`draw = ImageDraw.Draw(image)`

`# Draw a black filled box to clear the image.`
`draw.rectangle((0, 0, width, height), outline=0, fill=(0, 0, 0))`
`disp.image(image, rotation)`
`# Draw some shapes.`
`# First define some constants to allow easy resizing of shapes.`
`padding = -2`
`top = padding`
`bottom = height - padding`
`# Move left to right keeping track of the current x position for drawing shapes.`
`x = 0`


`# Alternatively load a TTF font.  Make sure the .ttf font file is in the`
`# same directory as the python script!`
`# Some other nice fonts to try: http://www.dafont.com/bitmap.php`
`font = ImageFont.truetype("/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf", 24)`

`# Turn on the backlight`
`backlight = digitalio.DigitalInOut(board.D22)`
`backlight.switch_to_output()`
`backlight.value = True`

`while True:`
    `# Draw a black filled box to clear the image.`
    `draw.rectangle((0, 0, width, height), outline=0, fill=0)`

    `# Shell scripts for system monitoring from here:`
    `# https://unix.stackexchange.com/questions/119126/command-to-display-memory-usage-disk-usage-and-cpu-load`
    `cmd = "hostname -I | cut -d' ' -f1"`
    `IP = "IP: " + subprocess.check_output(cmd, shell=True).decode("utf-8")`
    `cmd = "top -bn1 | grep load | awk '{printf \"CPU Load: %.2f\", $(NF-2)}'"`
    `CPU = subprocess.check_output(cmd, shell=True).decode("utf-8")`
    `cmd = "free -m | awk 'NR==2{printf \"Mem: %s/%s MB  %.2f%%\", ,,*100/ }'"`
    `MemUsage = subprocess.check_output(cmd, shell=True).decode("utf-8")`
    `cmd = 'df -h | awk \'$NF=="/"{printf "Disk: %d/%d GB  %s", ,,}\''`
    `Disk = subprocess.check_output(cmd, shell=True).decode("utf-8")`
    `cmd = "cat /sys/class/thermal/thermal_zone0/temp |  awk '{printf \"CPU Temp: %.1f C\", $(NF-0) / 1000}'"  # pylint: disable=line-too-long`
    `Temp = subprocess.check_output(cmd, shell=True).decode("utf-8")`

    `# Write four lines of text.`
    `y = top`
    `draw.text((x, y), IP, font=font, fill="#FFFFFF")`
    `y += font.getsize(IP)[1]`
    `draw.text((x, y), CPU, font=font, fill="#FFFF00")`
    `y += font.getsize(CPU)[1]`
    `draw.text((x, y), MemUsage, font=font, fill="#00FF00")`
    `y += font.getsize(MemUsage)[1]`
    `draw.text((x, y), Disk, font=font, fill="#0000FF")`
    `y += font.getsize(Disk)[1]`
    `draw.text((x, y), Temp, font=font, fill="#FF00FF")`

    `# Display image.`
    `disp.image(image, rotation)`
    `time.sleep(0.1)`

Go ahead and run the script by typing:

`python3 stats.py`

It should display some system information.
