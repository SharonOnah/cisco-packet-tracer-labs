# Configure a Wireless Router and Client (SOHO Home Network)

A Cisco Packet Tracer lab from Cisco Networking Academy. I set up a home network for a friend's house: cable internet and TV, a wireless router, two wired PCs and a wireless laptop.

## Topology
![Home Network Topology](images/topology.png)

## What I Did

**Part 1: Connected the devices**
- Ran coaxial cable from the cable splitter to the cable modem (internet) and to the TV (video), and confirmed the TV showed a picture.
- Used a copper straight-through cable to connect the cable modem to the router's Internet port.
- Connected the Office PC and Bedroom PC to the router's wired LAN ports (GigabitEthernet 1 and 2) with Ethernet cables.

**Part 2: Configured the wireless router**
- Set the Office PC to DHCP and noted the default gateway, which is the router's address.
- Opened the router's web interface in the PC's browser using the gateway address.
- Limited the DHCP server to a maximum of 10 users, since only a few devices would connect.
- Replaced the router's default admin password with a new one.
- Set up the wireless LAN.
- Enabled the 2.4 GHz radio, changed the SSID from the default to `MyHome`, and secured it with WPA2 Personal and a passphrase.

**Part 3: Connected clients and tested**
- Connected the laptop to the `MyHome` network and checked the link status and its IP address.
- Opened `skillsforall.srv` in the web browser on the Laptop, Office PC and Bedroom PC to confirm internet access from each.
- Confirmed the Bedroom PC received an address by DHCP.

## What I Learned
- How cable internet and TV share one coaxial line, and why a splitter separates them.
- How a home wireless router combines a switch, a DHCP server and a wireless access point.
- How DHCP gives clients an IP address and a default gateway automatically.
- Why routers ship with default credentials, and why those need changing straight away.
- Why wireless networks need encryption: WPA2 Personal was the strongest option on this router.
- How to verify a network end to end by loading an external site from each client.

## Tools
Cisco Packet Tracer
