[<<< Home](https://github.com/Spark-Concepts/xPRO/wiki) --- [To Update Firmware Page >>>](https://github.com/Spark-Concepts/xPRO/wiki/Updating-Firmware)<br><br>
<img src="http://cdn1.bigcommerce.com/n-ou1isn/hyslicv8/products/92/images/380/Labeled_website__65743.1409709467.1280.1280.jpg?c=2">

The xPRO project is a multi-axis motion control system. It is designed for CNC applications and other applications that require highly precise motion control. xPRO is meant to be a complete embedded solution for small/medium motor control. Here are some of the main features of the 2v2 hardware.

* Integrated motion control system with embedded microcontroller (Atmel ATmega328) 
* 4 stepper motor drivers ([TI DRV8825](http://www.ti.com/product/drv8825)) integrated on a single board 
* Stepper drivers handle 2.5 amps per winding which will handle [NEMA17](http://www.spark-concepts.com/nema-17-stepper-motor/) motors and most [NEMA23s](http://www.spark-concepts.com/nema-23-stepper-motor/)
* Accepts Gcode from USB port or Wireless (XBee, WiFly, or RN42)*, and interprets it locally on the board 
* 4-axis ready (3-axis control with GRBL version 0.8c - 4th axis may be cloned; XYZ + clone axis)
* Microstepping up to 1/32 
* 100% [GRBL version 0.8c](https://github.com/grbl/grbl) compatible
* Capable of powering from [ATX PSU](http://en.wikipedia.org/wiki/ATX#Power_supply) or dedicated [12-24V power supply](http://cdn1.bigcommerce.com/server2300/itwgldve/products/108/images/416/Power_supply_12V_30A_11__66927.1405390177.1280.1280.jpg)
* Emergency Stop to cut all motor power (with optional override)
* 12V and 5V outputs for powering peripherals (fans, pumps, vacuums)
* Quickly connect to [Stepper Motors](http://cdn2.bigcommerce.com/n-ou1isn/hyslicv8/products/88/images/411/DSC_0213_websized__21113.1410223082.1280.1280.png) and [limit switches](http://cdn1.bigcommerce.com/server2300/itwgldve/products/175/images/939/DSC03131__77781.1405390008.1280.1280.JPG) with 3.5mm screw terminals
* Expansion port for coming upgrades (handheld jog controller, integrated spindle speed control, etc.)

(*For CNC applications we recommend RN42-XV) 

## Hardware and Other Technical Details
xPRO version 2.2 (2v2) PRODUCTION boards are reflected in the xPRO hardware specs. 

* Atmel ATmega328 running at 16 Mhz 
* Pre-installed with [Arduino UNO Bootloader](http://arduino.cc/en/Hacking/Bootloader) and [GRBL version 0.8c](https://github.com/grbl/grbl)
* USB via [FTDI](http://www.ftdichip.com/Products/ICs/FT232R.htm) - (300 baud to 3 Megabaud) 
* [GPIO](https://github.com/Spark-Concepts/xPRO/blob/master/wiki/xPRO%20pinout.pdf) ports provide 3 inputs for limit / homing switches, 3 additional inputs for start/stop, reset and abort plus 3 output ports for spindle speed / direction, coolant or other uses 
* Easily [update firmware](https://github.com/Spark-Concepts/xPRO/wiki/Updating-Firmware) via USB
* Includes [ISP programming connector](http://support.atmel.no/knowledgebase/avrstudiohelp/mergedProjects/JTAGICEmkII/mkII/Images/ISP_connector.gif) (3x2) for Advanced Users - Note: Requires [Atmel AVRISP MKii programmer](http://store.atmel.com/PartDetail.aspx?q=p:10500054#tc:description), [ATMEL-ICE](http://www.atmel.com/tools/atatmel-ice.aspx) or other programmer with [PDI capability](http://en.wikipedia.org/wiki/Atmel_AVR#Programming_interfaces).

