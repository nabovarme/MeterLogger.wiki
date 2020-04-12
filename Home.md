### Set up build environment
MeterLogger for Kamstrup meters are programmed with a standard FT232RL FTDI USB to TTL serial adapter also used for Arduino. DTR pin is left unconnected. Here shown with a male-to-female adapter and a cap connected to the 3.3 V supply to help supplying power for the MeterLogger when programming the flash:

[[images/programmer_front.jpg]] [[images/programmer_back.jpg]]

It can be ordered from [Banggood](https://www.banggood.com/FT232RL-FTDI-USB-To-TTL-Serial-Converter-Adapter-Module-For-Arduino-p-917226.html) or [AliExpress](https://www.aliexpress.com/item/Free-Shipping-FT232RL-FT232-USB-TO-TTL-5V-3-3V-Download-Cable-To-Serial-Adapter-Module/2019244368.html)

MeterLogger is running at 3.3 V, so remember to configure the adapter for 3.3 V!

Schematic and PCB images can be found [here](Electronic) 

Given the serial programmer is connected to /dev/ttyUSB0, run:
```  
git clone https://github.com/nabovarme/MeterLogger.git
cd MeterLogger
sudo docker build -t meterlogger:latest .
docker run -t -i -v `pwd`:/meterlogger/MeterLogger -e BUILD_ENV="AP=1 NO_CRON=1 DEBUG_STACK_TRACE=1 EN61107=1 SERIAL=9999999 KEY=ef500c9268cf749016d26d6cbfaaf7bf" meterlogger:latest
docker run -t -i --device=/dev/ttyUSB0 -v `pwd`:/meterlogger/MeterLogger meterlogger:latest /bin/bash
```  

### Generate master key
```  
perl -e 'print map(chr(int rand(256)), 1..16)'|xxd -g 16
```  
and copy the generated key (ef500c9268cf749016d26d6cbfaaf7bf)

### Set meter up in database
in mysql client run:
```  
insert into `meters` (`serial`, `key`) values ('9999999', 'ef500c9268cf749016d26d6cbfaaf7bf');
```  

### Build and flash
Put jumper on pins marked 'PRG' and connect the serial programmer to the MeterLogger

[[images/meterlogger.jpg]] [[images/meterlogger_with_programmer.jpg]]

Run the following to clean, build and flash:
```  
KEY=<key> AP=1 make clean all flashall
```  

where &lt;key&gt; is the key copied in previous step.

### Configure MeterLogger
Power on the meter with the MeterLogger installed and wait for the wireless network named KAM_&lt;serial&gt; to appear. Connect to the network with the 16 first characters from the key as password.

The configuration webpage should now appear and MeterLogger can now be configured in a time window of 2 minutes.

For MeterLogger's in Kamstrup meters only the wireless network and password is needed to configure.

For impulse based loggers also the serial number, pulses/kWh and start reading is needed.
