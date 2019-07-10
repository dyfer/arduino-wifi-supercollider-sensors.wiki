# Adding board definition and the libraries
* adding the board: 
Arduino IDE: Board manager -> install Arduino SAMD boards
* Drivers: OSX - not needed; Windows - install
https://www.arduino.cc/en/Guide/MKR1000
* Libraries (Sketch - Include Library - Library Manager): 
  * WiFi101
  * OSC
  * MPU6050
# Examples:
1. ScanNetworks: File -> Examples -> WiFI101 -> ScanNetworks
2. Connect to campus network ([ConnectWithOrWithoutWPA](https://github.com/dyfer/arduino-wifi-supercollider-sensors/tree/master/arduino%20mkr1000%20basic%20examples/ConnectWithOrWithoutWPA))
3. Connect to network "bodysound" 
4. Webserver example ([SimpleWebServerWiFi](https://github.com/dyfer/arduino-wifi-supercollider-sensors/tree/master/arduino%20mkr1000%20basic%20examples/SimpleWebServerWiFi)) 
5. Basic OSC over UDP - send/receive - with SuperCollider
(Based on Examples -> OSC -> UDPSendBundle and UDPReceive)
[OSC_sendReceive](https://github.com/dyfer/arduino-wifi-supercollider-sensors/tree/master/arduino%20mkr1000%20basic%20examples/OSC_sendReceive) and [SuperCollider send/receive](https://github.com/dyfer/arduino-wifi-supercollider-sensors/blob/master/supercollider/01%20basic%20send%20receive%20message.scd)
6. Analog input -> OSC
