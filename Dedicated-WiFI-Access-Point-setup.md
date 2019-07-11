Using a dedicated access point is useful for reliable connection.

I've been following these rules in my projects using WiFi:
* get a dedicated WiFi router (access point) for your project
* required configuration is usually minimal:
  * set your router's admin password (don't leave the default one!)
  * set up WiFi's network name (SSID), as well as security (WPA/WPA2) and password
  * be aware that WiFi networks operate on a limited number of channels; sometimes your WiFi connection might seem to be weak, or the devices fail to connect; in that case it sometimes helps to change the wireless channel on the router
    * setting channel to _auto_ usually works fine, but if it doesn't consider manual selection
    * use router's tools or your system's WiFi diagnostics to determine which channels are occupied by other networks and what's their signal strength
    * channels 1, 6, and 11 are the ones with least interference with with other channels
    * if there is a strong network already operating on these channels, choose another one (not necessarily 1, 6, or 11)

* additionally you might want to check the following:
  * make sure that DHCP server is enabled for the local network (this will automatically assign IP addresses to devices connecting to your network) - it should be on by default
  * it might be a good idea to choose router's IP address that's different than the other local network you might be connecting to at the same time
    * 192.168.0.x is very common default network for home WiFi routers
    * to avoid issues, you might want to choose a different address for your router, like 192.168.12.1 or 10.45.0.1, see [Private network](https://en.wikipedia.org/wiki/Private_network))

Certain wireless routers (e.g. many Linksys models) maintain (mostly) DHCP assignment between reboots, which results in less need for configuration every time the system is turned on.

One caveat is that if you connect to this WiFi network to talk to your Arduino/sensors, you will loose internet access. There are at least 2 ways to solve this:
* connect router's WAN/internet port to a wired network with internet access
* use a wired connection between the router and your computer

I usually go with the second option. Another caveat with this approach is that, depending on your network configuration, your computer might try to use this connection to connect to the internet (and fail), instead of the WiFi connection that you normally use for internet access. I have solution to this on macOS (haven't tried that on other platforms). The solution is to change the order of network interfaces in `System Preferences`, so that the wired connection to the router is below your WiFi connection.