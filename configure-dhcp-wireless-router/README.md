# Configure DHCP on a Wireless Router

A Cisco Packet Tracer lab from Cisco Networking Academy. A home user wants to connect three PCs to a wireless router, and all three should get their IP addresses automatically from the router through DHCP.

## Objectives

- Connect 3 PCs to a wireless router
- Change the DHCP setting to a specific network range
- Configure the clients to get their address via DHCP

## Topology

One DHCP-enabled wireless router with PC0, PC1 and PC2 each connected to an Ethernet port using straight-through cables.

## What I did

**Part 1: Set up the network.** Added three generic PCs and connected each one to the router with a copper straight-through cable.

**Part 2: Checked the default DHCP settings.** Once the link lights turned green, I set PC0 to DHCP, noted the default gateway it received, and logged into the router's web interface (username `admin`, password `admin`) to look at the default Basic Setup page and the DHCP range.

**Part 3: Changed the router's IP address.** Set the router IP to `192.168.5.1` and saved. The old gateway address then stopped loading in the browser, which confirmed the change had worked. I renewed PC0's address by switching to Static and back to DHCP.

**Part 4: Changed the DHCP range.** Reopened the router at `192.168.5.1`, then:

- Changed the starting IP address from `192.168.5.100` to `192.168.5.126`
- Changed the maximum number of users to `75`
- Saved the settings and renewed PC0's address again

**Part 5: Enabled DHCP on the other PCs.** Selected DHCP in IP Configuration on PC1 and PC2 and recorded the addresses they received.

**Part 6: Verified connectivity.** From PC2's command prompt, ran `ipconfig` and then pinged the router and the other two PCs.

## Key settings

| Setting | Value |
|---|---|
| Router IP address | 192.168.5.1 |
| DHCP starting address | 192.168.5.126 |
| Maximum number of users | 75 |
| PC0 address | 192.168.5.126 |
| PC1 address | 192.168.5.127 |

## Verification

From PC2, all three pings succeeded with 0% packet loss:

- `ping 192.168.5.1` (the router)
- `ping 192.168.5.126` (PC0)
- `ping 192.168.5.127` (PC1)

![Ping test from PC2](images/ping-test.png)

## What I took from it

DHCP hands out addresses starting from whatever start address is set on the router, so changing the range changes which addresses the PCs get. After changing the router's own IP, the clients had to renew their leases before they picked up the new network.

## Files

- `Configure DHCP on a Wireless Router.pka` is the Packet Tracer activity file
- `images/ping-test.png` is the ping test screenshot
