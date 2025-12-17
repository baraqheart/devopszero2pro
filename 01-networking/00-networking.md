# Networking Concepts for DevOps

## Introduction to Networks

Networks are categorized by their geographical scope and purpose.

*   **LAN (Local Area Network)**: A network covering a small geographic area, like a home, office, or data center. High data transfer rates and low latency.
    *   *Example*: A Kubernetes cluster where nodes communicate over a private 10.x.x.x subnet within a single availability zone.
*   **WAN (Wide Area Network)**: Spans large physical distances, connecting multiple LANs. Often uses leased telecommunication lines or the public Internet.
    *   *Example*: Connecting an on-premise data center in New York to an AWS VPC in London via Direct Connect or VPN.
*   **MAN (Metropolitan Area Network)**: Larger than a LAN but smaller than a WAN, typically covering a city or campus.
    *   *Example*: An ISP's fiber ring connecting multiple office buildings in a city center.

## Network Interfaces

A network interface is the point of interconnection between a computer and a network.

*   **Physical Interface**: The actual hardware (NIC - Network Interface Card).
    *   *Example*: The Ethernet port on a server, often identified as `eth0` or `eno1` in Linux.
*   **Virtual Interface**: Software-defined interfaces that don't correspond 1:1 with hardware.
    *   *Example*: `lo` (loopback) for localhost communication, `docker0` bridge for container networking, or `tun0` for VPN connections.

## MAC Addresses (Media Access Control)

A unique 48-bit identifier assigned to a network interface controller (NIC) for use as a network address in communications within a network segment (Layer 2).

*   **Format**: Hexadecimal, e.g., `00:1A:2B:3C:4D:5E`.
*   **Structure**: The first 3 bytes are the OUI (Organizationally Unique Identifier) indicating the manufacturer; the last 3 bytes are unique to the device.
*   **Usage**: Switches use MAC addresses to forward frames to the correct physical port. ARP (Address Resolution Protocol) maps IP addresses to MAC addresses.

## Data Units: Packets, Frames, and Payload

Data encapsulation changes as it moves down the OSI model layers.

*   **Frame (Layer 2)**: The unit of data at the Data Link Layer. It encapsulates packets.
    *   *Header*: Contains Source/Destination MAC addresses.
    *   *Trailer*: CRC (Cyclic Redundancy Check) for error detection.
*   **Packet (Layer 3)**: The unit of data at the Network Layer. It encapsulates the segment/datagram.
    *   *Header*: Contains Source/Destination IP addresses (TTL, Protocol, etc.).
*   **Payload**: The actual data being carried (e.g., an HTTP request body or a JSON object).
    *   *Context*: Inside a frame, the packet is the payload. Inside a packet, the TCP segment is the payload.

## Ports and Protocols

*   **Protocol**: A set of rules defining how data is exchanged.
    *   *TCP (Transmission Control Protocol)*: Connection-oriented, reliable, ensures delivery (e.g., SSH, HTTP).
    *   *UDP (User Datagram Protocol)*: Connectionless, faster, no guarantee of delivery (e.g., DNS queries, video streaming).
*   **Port**: A logical endpoint for communication, identified by a 16-bit number (0-65535).
    *   *Well-known Ports (0-1023)*: Reserved for system services (e.g., 22 for SSH, 80 for HTTP, 443 for HTTPS).
    *   *Registered/Dynamic Ports*: Used by user applications or ephemeral client connections (e.g., a random high port like 54321 used by a browser tab).

## Traffic Types

*   **Unicast**: One-to-One communication. Data is sent from one sender to a specific recipient.
    *   *Example*: An SSH session from your laptop to a server.
*   **Broadcast**: One-to-All communication. Data is sent to all devices in the network subnet.
    *   *Example*: ARP requests ("Who has IP 192.168.1.5?"), DHCP discovery.
*   **Multicast**: One-to-Many communication. Data is sent to a specific group of interested recipients.
    *   *Example*: VXLAN traffic in overlay networks, or a heartbeat signal in a high-availability cluster (like Corosync/Pacemaker).

## **2. OSI & TCP/IP Models**

* OSI 7-layer model (Physical, Data Link, Network, Transport, Session, Presentation, Application)
* TCP/IP 4-layer model (Link, Internet, Transport, Application)
* Encapsulation and decapsulation
* Protocol mapping to layers (HTTP, TCP, UDP, IP, Ethernet)
