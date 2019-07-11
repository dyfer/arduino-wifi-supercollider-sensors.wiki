This is a very basic outline that should help with understanding the communication protocols we're using

# Layers
* the most common [TCP/IP model](https://en.wikipedia.org/wiki/Internet_protocol_suite) assumes 4 layers of functionality in networks:
  * application (e.g. OSC) (see below)
  * transport (TCP vs UDP)
  * internet (IP address)
    * IP address vs URL; DNS service
  * link (WiFi or ethernet)

See image from Wikipedia 
By en:User:Cburnett original work, colorization by en:User:Kbrose - Original artwork by en:User:Cburnett, CC BY-SA 3.0, https://commons.wikimedia.org/w/index.php?curid=1546338
![network layers](https://upload.wikimedia.org/wikipedia/commons/3/3b/UDP_encapsulation.svg)

# Protocols
* [TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol) vs [UDP](https://en.wikipedia.org/wiki/User_Datagram_Protocol)
* OSC - the [Open Sound Control](http://opensoundcontrol.org/introduction-osc)
  * messages are generally in a form of an "address" and "value" or "values", for example:
    * /any/name
    * /any/name, 1 
    * /any/name, 1, 23.4, "random characters"
    * in general, most data types can be sent
  * provides universal control system on the network (not only for sound!)
  * can be done over UDP or TCP (UDP more common)

# Typical network configuration
* Each device on a network has an IP address
* applications/services "listen" (await messages) on a give port
* connecting:
  * with UDP, just send message to a given IP and port
  * with TCP, a connection needs to be established first
* *we need to know what's our IP address*
  * Mac: System Preferences -> Network -> (network interface)
    * or in terminal: `ifconfig` 
    * find applicable network interface on the list (`en0` is usually the WiFi interface on MacBooks)
    * `inet` is the IP address;
  * Windows: Control Panel -> Network -> ... -> ... -> ... (...)
    * or in command prompt (`cmd.exe`): `ipconfig`
    * find applicable network interface on the list
    * `IPv4` is the IP address

