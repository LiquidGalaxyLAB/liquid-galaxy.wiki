### Liquid Galaxy Installation Tips - by the community!  

**Drivers.ini Method**

1: Use a NAT network for testing, but bridged adapter (in VM settings) if you’d like to use apps (LGxEDU, LGController, OSC controller, etc.)  

2: If using Bridged **set promiscuous mode to allow all.**  

3: If using apps or other LG media like Wikimedia make sure you’re using a install.sh setup and not one with a drivers.ini edit, as the scripts will look for files available in an install.sh setup.  

5: If nothing’s syncing or the Google Earth appears black try restarting the VMs, sometimes you’ve started the slave install before the master install or other minor bugs exist, which can usually be fixed with a relaunch.  

6: If the slaves don’t sync, check the ports in the drivers.ini and check everything can ping via the ping command - ping x.x.x.x -b and ping x.x.x.x to check broadcast and individual addresses.  

7: If the slaves aren’t connecting, make sure that they are on the same NAT or bridged network, which can be found under preferences of VirtualBox. Ensure that they are connected on the same WiFi network (or Ethernet.)  

8: Use the broadcast address in both drivers.ini method and install.sh method.   

9: To find the broadcast IP, type in “ifconfig”, then search for the numbers after “broadcast”. It should end with .255   



**Install.sh Method**

1: You may have to manually enable port forwarding in your router settings to forward traffic from port 22 to another port (check router sticker for admin setting website).  

2: If the slaves are still not connecting to the master, then disable firewall on master and slaves by running two commands:  

`sudo ufw disable`  
`sudo iptables -F`  

3: If the slaves and the master still aren’t connecting, then type in the command: `sudo gedit /etc/ssh/sshd_config`. Check if a “#” is in front of the Port 22 line; if so, delete it.  

4: If the slaves are offset a little too much (e.g. 42 degrees instead of 36.5), try manually editing the drivers.ini to adjust the yawOffset to 36.5 or -36.5 (depending on which slave). [An open pull request that will fix this issue is linked [here](https://github.com/LiquidGalaxyLAB/liquid-galaxy/pull/11)]  

**General Troubleshooting for Apps**  

1: Use the install.sh method for testing apps as most LG apps rely on the KML API to move google earth to the desired destination.  

2: Ensure your KML API is working properly by visiting http://localhost:PORT/kml/flyto/10/10/1000 (Replace “PORT” with the PORT KML API is installed and configured onto)in a web browser. If the Liquid Galaxy flies to the specified location, everything should be working.  

