Welcome to the robocar wiki!

Robocar a python program to control a RC car with OpenCV on Raspberry Pi

## Install Python and OpenCV on Raspberry Pi

`sudo apt-get update`

`sudo apt-get upgrade`

`sudo apt-get install python-opencv`

`sudo apt-get install python-smbus`

The following Python packages are used: PiCamera, numpy, imutils, cv2, smbus, flask. In case they are missed, you can install them with pip, e.g.

`pip install imutils`

## make sure you have i2c-tools installed on Raspberry Pi

`sudo apt-get install i2c-tools`

Check i2c-tools and i2c interface work correctly:

`pi@raspberrypi:~ $ i2cdetect -r -y 1`

     `0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f`

`00:          -- -- -- -- -- -- -- -- -- 0c 0d 0e 0f `

`10: 10 11 12 13 -- -- -- -- -- -- -- -- -- -- -- -- `

`20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- `

`30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- `

`40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- `

`50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- `

`60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- `

`70: -- -- -- -- -- -- -- --                        `