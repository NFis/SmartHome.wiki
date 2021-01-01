Welcome to my SmartHome wiki!

### 1. Synology DS218+ NAS

   additional external SSD with SATA to USB-Converter over USB at DS218+

   runs out of the box, is mounted as /volumeUSB1/usbshare (Windows share: ../usbshare1)

### 2. external Zigbee-Stick over USB at DS218+

   CC2652 ZigBee coordinator or OpenThread router from Slaesh [https://slae.sh/projects/cc2652/](https://slae.sh/projects/cc2652/)

   DS218+ needs manual installation of USB-driver: UsbSerialDrivers_apollolake-6.2_6-7.spk [www.jadahl.com](http://www.jadahl.com/drivers_6.2/?arch=apollolake)

   Zigbee-Stick is mounted to /dev/ttyUSB0

### 3. IoT-Stuff

   Sonoff switches, switches with power, all reflashed with tasmota [Tasmota](https://tasmota.github.io/docs/)

   Tuya original plugs

   EMS-ESP (Gateway EMS-bus of Buderus gas heating device and WLAN), see [EMS-ESP](https://github.com/proddy/EMS-ESP)

   a lot of ESP8266 boards (WEMOS mini, ESP32, ...) with a lot of sensors connected (temperature, humidity, motion, CO2)

   Philips Hue with Bluetooth/Zigbee

   Zigbee motion detectors from Lidl (Silvercrest)

   Zigbee door contacts (Xiaomi)

   Homematic Gateway CCU21 (connects via 868 MHz to motion detectors, switches, radiator thermostat)

### 4. Software
* On Synology DS218+:

  Docker with following containers:

  - mosquitto mqtt broker 
  - zigbee2mqtt connects Zigbee to mqtt broker 
  - Home Assistant

  These containers are using the external SSD for their configuration, databases, logfiles etc.
 
  The docker configuration is managed via docker-compose (docker-compose.yml).

* Tools

  remote access to DS218:

  - putty with ssh

  mqtt visualization/debugging:

  - MQTT Explorer

  configuration Home Assistant:
 
  - browser

  Visualization Smart home: 

  - browser

  - Home Assistant App (Android and iOS)

  Notification:

  - pushbullet App

  - Home Assistant App

  software development:
 
  - Visual Studio Code with Plugins PlatformIO, yaml, C++, docker-compose

  - Arduino IDE
  



