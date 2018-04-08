<h3>This page contains information regarding the Papilio One 250K development  board.</h3>

**[Papilio Quick Start Guide:](http://papilio.cc/index.php?n=Papilio.GettingStarted)** This guide covers the basics of installing software and drivers needed to load the various projects that you can create or download to the Papilio Platform hardware. It also includes the loading of the "Hello World" bitstream that blinks pins and outputs an ASCII table over the serial port.

**[The Papilio Loader:](http://papilio.cc/index.php?n=Papilio.PapilioLoaderV2)** A multi-platorm application that will make using the Papilio FPGA boards a whole lot easier.

**Papilio Loader Requirements:**

* [JRE(Java Runtime Enviroment) v1.6](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [FTDI drivers](http://www.ftdichip.com/Drivers/D2XX.htm)

----------------------------------------------------------------------------------------------------------------------
**Steps to Loading/Running the "Hello World" bitstream**

**Step 1:** Download the [Papilio Loader GUI 2.8](http://forum.gadgetfactory.net/files/file/10-papilio-loader-gui/).

**Step 2:** Install the Papilio Loader GUI 2.8.

**Step 3:** Download the ["Hello World" bitstream](http://papilio.cc/index.php?n=Papilio.P1QuickstartSketch).

**Step 4:** Double-Click the downloaded "Hello World" bitstream to upload it to the Papilio One 250K.

**Step 5:** Check if the upload was successful by opening serial connection at a 9600 baudrate on the COMM port the Papilio One 250K is connected to. If successful you should see the ASCII library being displayed on the terminal.

----------------------------------------------------------------------------------------------------------------------
**[ZAP IDE Quick Start Guide:](http://papilio.cc/index.php?n=Papilio.ZAPIDE)** The ZAP IDE **[1]**, which stands ZAPUino Arduino Papilio, was specially designed for any easy user experience with the Soft Processor **[2]** on the Papilio FPGA board. The ZAP IDE has everything that is needed to start running sketches on both the AVR8 **[3]** and ZpUino **[4]** Soft Processors.

**[1]** An integrated development environment (IDE) is a software application that provides the software developer many features for authoring, modifying, compiling, deploying, and debugging software.

**[2]** A microprocessor core that can be fully implemented using logic synthesis.

**[3]** The [AVR8 Soft Processor](http://papilio.cc/index.php?n=Papilio.AVR8ShiftyVariant) is patterned after the [ATmega103](http://pdf.datasheetcatalog.com/datasheets2/28/287528_1.pdf) chip from Atmel. The AVR8 Soft Processor is very close in architecture to the ATmega8 which was used for the first Arduino.

**[4]** The [ZAPUino Soft Processor](http://papilio.cc/index.php?n=Papilio.ZPUinoUserGuide) is a 32-bit processor running at 100Mhz. The ZAPUino Soft Processor designed to be used with the Arduino IDE. It requires that a bit file be loaded to the Papilio before you can load a sketch and the Burn Bootloader option makes loading the correct bit file easy.

----------------------------------------------------------------------------------------------------------------------
**[Papilio Xilinx ISE WebPack VHDL Getting Started:](http://papilio.cc/index.php?n=Papilio.GettingStartedISE)** This guide shows how to get a simple VHDL disign up and running on the Papilio Hardware.
