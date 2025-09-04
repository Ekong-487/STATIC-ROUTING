Static Routing Practice using Cisco Packet Tracer
📌 Overview

This lab demonstrates the configuration of static routing across three routers to allow communication between two end devices located in different LANs.
The goal is to manually configure routes on each router so that all networks become reachable without using a dynamic routing protocol.

🖥️ Topology

Routers: 3 (Router2, Router0, Router1)

Switches: 2

PCs: 4 (two in each LAN)

Networks Used

LAN A: 192.168.1.0/24

LAN B: 192.168.3.0/24

WAN link 1: 10.0.0.0/30

WAN link 2: 10.0.0.4/30

⚙️ Configuration Steps
1. Assign IP addresses

Each router interface is configured with an IP address from the correct subnet. PCs are assigned IPs in their LAN with the default gateway set to the router’s interface.

2. Configure static routes

Static routes were added on each router so they know how to reach the remote LANs.

Example:

ip route 192.168.3.0 255.255.255.0 10.0.0.2
ip route 192.168.1.0 255.255.255.0 10.0.0.5

3. Verify connectivity

End-to-end connectivity was tested using the ping command between PCs in different LANs.


✅ Results

Devices in 192.168.1.0/24 can communicate with devices in 192.168.3.0/24 through static routing.

Routing tables were manually built, and ping confirmed successful communication.

🚀 Takeaways

Static routing requires careful planning of next-hop IPs.

Missing or incorrect routes cause Destination host unreachable.

Once all routers know the paths to all networks, communication succeeds.