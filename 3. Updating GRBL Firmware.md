[<<< What is xPRO](https://github.com/Spark-Concepts/xPRO/wiki/What-is-XPRO) --- [To xPRO Hook-up Page >>>](xPRO-Start)<br><br>
**Update your CNC xPRO GRBL to future firmware versions!**

This wiki is the CNC xPRO user manual and hook-up guide. We (Spark Concepts) maintain it, but it's an open wiki. If you want to post wiki-type stuff, feel free to do it here. Please let us know via a github Issue if it's anything major. Github Issues are good for requested changes and discussions.

##Method 1: Update firmware using [XLoader](http://xloader.russemotto.com/)
![XLoader](https://github.com/Spark-Concepts/xPRO/blob/master/wiki/XLoader.JPG)

[XLoader](http://xloader.russemotto.com/) is a simple program that can be used to upload your own [*.hex files](https://github.com/Spark-Concepts/xPRO/tree/master/Firmware) to arduino compatible boards without the need for a flash programmer. 
![9p Header](https://github.com/Spark-Concepts/xPRO/blob/master/wiki/20140913_222040.jpg)
Then simply start XLoader.exe, pick a hex file and press upload. That’s it

## Update firmware using AVR Studio with an AVRISPMKII programmer
Updating your xPRO firmware requires that you download AVR Studio or Arduino IDE and have access to an AVRISPMKII programmer or use an [Arduino UNO configured as an ISP](http://arduino.cc/en/Tutorial/ArduinoISP). If any of the above mentioned requirements seem unknown to you you might want to use method 1 or 2 instead.   

## Update firmware using [Arduino UNO configured as an ISP](http://arduino.cc/en/Tutorial/ArduinoISP)

## Use your xPRO as an Arduino






Method 3 instructions can be found: here/

PROS
•Able to update grbl to future firmware versions as many times as needed / you like. 
•You can use any version of the Arduino UNO to load grbl onto.


CONS
•Requires the use of Windows. 
•Requires registration at AVR to download AVR Studio 4. 
•Requires the purchase of an [http://www.mouser.com/Search/ProductDetail.aspx?qs=sGAEpiMZZMsaJrqdZ%252b6EWyua%252bG%2FwcOQP26MNKN%252bCIDE%3D AVRISP mkII]. ($33.75) 
•YOU have to walk through the loading steps to load grbl. 
•If you click any wrong settings in AVR Studio (fuse sections) you can brick your Arduino.'''
'''
