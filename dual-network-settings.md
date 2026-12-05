# Joe's simple NetworkManager setup 

🚨 avahi grabs the last IP configured for name resolution so setup your IP addresses in descending order ending with your preferred address last.

By default ubuntu sets up every connection with DHCP. To properly configure your connections first turn off all ethernet connections in the Network settings dialog.
![networkmanager_wired](./networkmanager_wired.png)
To make things simple be sure to disable ipv6 under the IPV6 tab first and remember to disable both connections.
![networkmanager_ipv6](./networkmanager_ipv6.png)
Before we can configure each wired connections you must disable automatic "DNS" while "Automatic (DHCP)" is selected.  After you enter your custom dns|routes address you can then select "Manual".
Eth2 need both automatic "DNS" and "Routes" disabled.  Now just enter the IP information as shown below.
![networkmanager_eth1](./networkmanager_eth1.png)![networkmanager_eth2](./networkmanager_eth2.png)
Now just enable the configured ethernet connections.  You can verify by pinging your router, a switch, a poe camera,  a wireless camera, and finally google or any other external website.

sudo ping 192.168.1.1 (router)
sudo ping homeassistant.local (server)
sudo ping 192.168.2.2 (switch)
sudo ping 192.168.3.252 (poe camera)
sudo ping 192.168.4.206 (wireless camera)
ip route 

Static IPs with a custom dns for adblocking, internet and lan on eth1, poe camera switch on isolated eth2,
wireless connections on a isolated internal access point.  Each segment is isolated from each other,  but system has access to all segments and has accessible ntp servers on 192.168.1.1, 192.168.2.9, 192.168.3.9, and 192.168.4.1