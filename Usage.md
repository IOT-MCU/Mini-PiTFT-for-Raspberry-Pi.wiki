Welcome to the Mini-PiTFT-for-Raspberry-Pi wiki!
# 1.Hardware install
![](https://github.com/IOT-MCU/Mini-PiTFT-for-Raspberry-Pi/blob/master/picture/Pi%20TFT1.14%20inch%20v1.0_2.jpg)

# 2.Python Installation of RGB Display Library<br>
Once that's done, from your command line run the following commands:<br>

`sudo pip3 install adafruit-circuitpython-rgb-display`<br>
`sudo pip3 install --upgrade --force-reinstall spidev`<br>
If your default Python is version 3 you may need to run 'pip' instead. Just make sure you aren't trying to use CircuitPython on Python 2.x, it isn't supported!<br>

If that complains about pip3 not being installed, then run this first to install it:<br>

`sudo apt-get install python3-pip`<br>

## DejaVu TTF Font<br>

Raspberry Pi usually comes with the DejaVu font already installed, but in case it didn't, you can run the following to install it:

`sudo apt-get install ttf-dejavu`<br>
## Pillow Library<br>
We also need PIL, the Python Imaging Library, to allow graphics and using text with custom fonts. There are several system libraries that PIL relies on, so installing via a package manager is the easiest way to bring in everything:

`sudo apt-get install python3-pil`<br>
## NumPy Library<br>
A recent improvement of the RGB_Display library makes use of NumPy for some additional speed. This can be installed with the following command:<br>

`sudo apt-get install python3-numpy`<br>

# Python Stats Example
We can also display some stats about your Pi such as the IP address, resource usage, and even the CPU Temperature. Start by saving the code below as stats.py in your home directory on your Raspberry Pi.

## 1.14 Pi TFT

[Pi TFT1.14 inch v1.0 stats.py](https://github.com/IOT-MCU/Mini-PiTFT-for-Raspberry-Pi/blob/master/code/Pi%20TFT1.14%20inch%20v1.0%20stats.py)

Go ahead and run the script by typing:

`python3 Pi TFT1.14 inch v1.0 stats.py`

It should display some system information.
![](https://github.com/IOT-MCU/Mini-PiTFT-for-Raspberry-Pi/blob/master/picture/Pi%20TFT1.14%20inch%20v1.0.jpg)

## 1.3 Pi TFT

[Pi TFT 1.3 inch v1.0 stats.py](https://github.com/IOT-MCU/Mini-PiTFT-for-Raspberry-Pi/blob/master/code/Pi%20TFT%201.3%20inch%20v1.0%20stats.py)

Go ahead and run the script by typing:

`python3 Pi TFT 1.3 inch v1.0 stats.py`

It should display some system information.
![](https://github.com/IOT-MCU/Mini-PiTFT-for-Raspberry-Pi/blob/master/picture/Pi%20TFT%201.3%20inch%20v1.0%20_1.jpg)

