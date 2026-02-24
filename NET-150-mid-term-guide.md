* 4 common LAN Topologies
  * Star (most common): all connected to a central switch/hub.
  * Mesh: all devices connected to each other. (impractical at large scale)
  * Ring: each device is connected to two others around it, forming a ring. Everyone can see everyone else's traffic, and only one point of failure is needed.
  * Bus: all devices share one connected route.
* Types of Networks
  * WAN: Wide (Country, Continent)
  * MAN: Metropolitan (City)
  * LAN: Local (Room, Building, Campus)
  * PAN: Personal (Square Meter Around Person)
* Physical Address (aka MAC Address)
  * Unique identifier given to different pieces of hardware to differentiate them from each other;
* Important Windows Commands
  * ipconfig: tells you your IP and mac address.
  * ping: will ping entered IP address.
  * tracert: will tell you number of hops to get to entered IP address.
* OSI Model layers
  * Layer 7 (Application) - Interacts directly with software applications, enabling network services (e.g., HTTP, FTP, SMTP)
  * Layer 6 (Presentation) - Formats, encrypts, and compresses data for the application layer to ensure it is readable.
  * Layer 5 (Session) - Manages, maintains, and terminates connections (sessions) between local and remote applications.
  * Layer 4 (Transport) - Handles end-to-end communication, flow control, and error correction (e.g., TCP, UDP).
  * Layer 3 (Network) - Manages logical addressing and routing, directing data packets between different networks (e.g., IP).
  * Layer 2 (Data Link) - Provides node-to-node data transfer, handles physical addressing (MAC addresses), and error detection/correction.
  * Layer 1 (Physical) - Transmits raw bitstreams over physical mediums like cables, hubs, and network adapters.
* Role of a "router"
  * Connects all of the devices within a network to each other, and the outer internet.
* Network Hub
  * Layer 1 device that broadcasts all received data to all devices.
* Network Switch
  * Layer 2 device that caches MAC addresses to their destination to optimize traffic.
* Broadcast Domain
  * a logical division of a computer network where all connected devices receive broadcast traffic (data frames) sent by any member, typically bounded by routers or virtual LANs (VLANs) F
* Default Gateway
  * a network node—typically a router—that serves as the access point or "exit door" for data traveling from a local network to external destinations, such as the internet
* Purpose and function of ARP
  * Caches MAC addresses to IP addresses to optimize network traffic.
* IPv4 Addresses
  * a unique 32-bit numeric identifier assigned to every device (computer, phone, printer, server) connected to a network. (0.0.0.0-255.255.255.255)
* Role of subnet mask
  * A subnet mask is a 32-bit number used to divide an IP address into distinct network and host components, allowing devices to determine if a destination is on the local network or requires routing. It enables network segmentation for improved security, reduced broadcast traffic, and better network organization. (0.0.0.0-255.255.255.255)
* Simple subnetting [VLSM-Table.pdf](https://github.com/user-attachments/files/25445578/VLSM-Table.pdf)
  * Selecting the correct subnet mask
  * Identifying the Network Address (all 0's in Host ID)
  * Identifying the Broadcast Address (all 1's in the Host ID)
  * Identifying useable host ranges in a subnet
* Reserved "private" IP addresses
  * 10.0.0.0–10.255.255.255, 172.16.0.0–172.31.255.255, and 192.168.0.0–192.168.255.255