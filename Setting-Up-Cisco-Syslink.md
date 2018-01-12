After installing CentOS7 DVD, we resetted the cisco e2000 linksys to its factory settings. Also deactivated the connection to NEO temporarily to avoid connection conflicts. 

Once resetted, login to 192.168.1.1 using "admin" as username and password. There you can change the SSID(saturn), default gateway, allow DHCP or static IP, etc.

For outside devices that access the cisco linksys will be in the network: 192.168.2.0 while any devices connected to the internet port or 4 ethernet ports will be on the 192.168.3.0/24 network.

To access the GUI settings for the linksys, make sure the ethernet cable is in one of the 4 ethernet ports. Also to go to `/etc/sysconfig/network-scripts` to change the laptop's IP to the 192.168.2.0 network. 

The laptop always 192.168.2.100 or 192.168.3.100. The linksys will use the laptop's IP(192.168.3.100) as a route to Victoria, to the cable modem, to the Internet. 

Final part is to allow ipforwarding and configuring firewalld to let laptop control the traffic from the linksys. 

