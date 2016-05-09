As I said in introduction I used two LEDs, two Arduino Uno, two pushbuttons, one LCD, one RF wireless transmitter, one RF wireless receiver and a potentiometer for my final project. For the pushbutton and LED, it’s very easy to use. I will talk more about the RF wireless transmitter and the receiver.
![](http://social.technet.microsoft.com/wiki/cfs-filesystemfile.ashx/__key/communityserver-wikis-components-files/00-00-00-00-05/8640.Arduino-Uno.png)

First,The micro controller for my project is Ardunio UNO. The operating voltage for the Arduino UNO is 5V, which is enough for my Wireless and LCD. It has 14 digital I/O pins and 6 analog input pins. The DC current per I/O pin is 20 mA. I use Ardunio UNO to control all the chips. I use MX-05V/XD-RF-5V and these are the image for them.
![](http://i.ebayimg.com/images/g/dw8AAOSwPcVVgYpj/s-l500.jpg)

The right one is the receiver and the left one is the transmitter. For the transmitter, we just need to connect the VCC, ground and one digital pin. I use pin 12 for my project. Also I use pin 11 for my pushbutton and pin 13 for my LED.
(I don't know how to upload the picture from my phone here but I will upload the picture in the code side)
For the receiver, there are four pins, two of them are Vcc and ground. The receiver has one digital input and one analog digital input. I use pin 11 for my receiver. Also I use pin 8 for my pushbutton and pin 13 for my LED. 

![](http://www.dfrobot.com/wiki/images/thumb/e/e8/I2C_LCD1602_TOY0046.jpg/400px-I2C_LCD1602_TOY0046.jpg)[lcd 1602]

I use LCD 1602 as my output. This LCD has a parallel interface. It has a register pin, a Red/White pin, an enable pin, 8 data pins, a display contrast pin, a power supply pin and LED backlight pin (+ and -). The code is very simply and easy to use. 