## Welcome to the TechnionFormulaGUI wiki!

### To setup:
* Follow instructions in each project at [OS Mbed](https://os.mbed.com/users/wardm/code/) to deploy devices binaries
* After installing binaries on all devices
* Connect "Forumla_Nucleo_Reader" to sensors data input 
* Connect "Formula_LoRa_Transmitter" to [UART](https://en.wikipedia.org/wiki/Universal_asynchronous_receiver-transmitter) output from "Forumla_Nucleo_Reader" device (this part did not work for us, see details below)
* Connect "Formula_LoRa_Receiver" to desired PC with GUI installed (see "How to use" for details on installation)
* Open GUI

### To use:
* Java 8: [install](http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)
* RXTX library for Windows: please follow installation instructions [here](http://jlog.org/rxtx-win.html)
* Download and extract latest [release](https://github.com/ward-mattar/TechnionFormulaGUI/releases)
* Make sure LoRa and Nucleo devices are connected to their respective sources
* Run 'Technion Formula GUI.exe'

***

### To continue development:
* Follow instruction above: install Java and RXTX
* Import this repository to NetBeans
* Import all the libraries in [TechnionFormulaGUI/lib](https://github.com/ward-mattar/TechnionFormulaGUI/tree/master/lib) to project
* Update image relative links in code to test GUI, but release must reference ./resources/* or ./lib/*
* Optional: We used implementations of car gauges and speedometer from [harmoniccode](https://harmoniccode.blogspot.co.il/search/label/steelseries), you could change them or add to display more info
* Download [termite](https://termite.soft112.com/) in order to communicate with Nucleo and LoRa devices
* To use Termite, open software while device are connected:
1. `Click Settings`
2. `Set "Baud Rate" to 230400`
3. `Select COM port corresponding to you device`
4. `Select OK. If successful you can view printed text from device and send to it`
* Follow instructions in each project at [OS Mbed](https://os.mbed.com/users/wardm/code/) to change/deploy devices binaries

***

### What can it do? Now it's possible to:
1. Run devices while they are connected to PC (not using other DC sources like batteries or 5V pins)
2. See data from "Forumla_Nucleo_Reader" sensor pins using Termite terminal
3. Transmit data between devices by giving comma-separated numbers (13 values) using Termite terminal to "Formula_LoRa_Transmitter", which transfers them wirelessly to "Formula_LoRa_Receiver" and it in turn display them on GUI
(or on Termite, but not both simultaneously)
### What still to be done?
* We could not figure out how to make the devices run on power sources other than USB port (connected to PC)
* We could not connect "Formula_LoRa_Transmitter" to "Forumla_Nucleo_Reader" via UART port in order to read data directly from source