Welcome to the Mini-PiTFT-for-Raspberry-Pi wiki!
# 1.Hardware install
![](https://github.com/IOT-MCU/Mini-PiTFT-for-Raspberry-Pi/blob/master/picture/Pi%20TFT1.14%20inch%20v1.0_2.jpg)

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

[Pi TFT1.14 inch v1.0 stats.py](https://github.com/IOT-MCU/Mini-PiTFT-for-Raspberry-Pi/blob/master/code/Pi%20TFT1.14%20inch%20v1.0%20stats.py)

Go ahead and run the script by typing:

`python3 stats.py`

It should display some system information.
![](https://github.com/IOT-MCU/Mini-PiTFT-for-Raspberry-Pi/blob/master/picture/Pi%20TFT1.14%20inch%20v1.0.jpg)