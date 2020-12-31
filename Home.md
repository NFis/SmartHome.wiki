Welcome to my SmartHome wiki!

### 1. Synology DS218+ NAS

   additional external SSD with SATA to USB-Converter over USB at DS218+

   runs out of the box, is mounted as /volumeUSB1/usbshare (Windows share: ../usbshare1)

### 2. external Zigbee-Stick over USB at DS218+

   CC2652 ZigBee coordinator or OpenThread router from Slaesh

   DS218+ needs manual installation of USB-driver: UsbSerialDrivers_apollolake-6.2_6-7.spk

   Zigbee-Stick is mounted to /dev/ttyUSB0

### 3. IoT-Stuff

   Sonoff switches, switches with power, all reflashed with tasmota

   Tuya original plugs

   EMS-ESP (Gateway to Buderus Heating), see [EMS-ESP](https://github.com/proddy/EMS-ESP)

   a lot of ESP8266 boards (AI-Thinker, WEMOS mini, ESP32, ...) with a lot of sensors connected (temperature, humidity, motion, CO2)

   Philips Hue with Bluetooth/Zigbee

   Zigbee motion detectors from Lidl (Silvercrest)

   Zigbee door contacts (Xiaomi)

   Homematic Gateway CCU31 (connects via 868 MHz to motion detectors, switches, radiator thermostat)