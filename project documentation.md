project-documentation.md
SMALL OFFICE NETWORK DESIGN AND SECURITY IMPLEMENTATION
1. About this project
I built this project using Cisco Packet Tracer to understand how a small office network can be designed, configured and secured. The idea was to create a network for different departments, where each department has its own network but can still access shared resources like the office server.
While building it, I explored VLANs, DHCP, inter-VLAN routing and Access Control Lists (ACLs).

2. What i wanted to achieve
I built this project using Cisco Packet Tracer to understand how a small office network can be designed, configured and secured.

The idea was to create a network for different departments, where each department has its own network but can still access shared resources like the office server.

While building it, I explored VLANs, DHCP, inter-VLAN routing and Access Control Lists (ACLs).

2. What I Wanted to Achieve

The main goal was to create a simple office network with better network separation and controlled communication.

I wanted to:
#Separate departments using VLANs.
#Assign IP addresses automatically using DHCP.
#Allow communication between different networks through a router.
#Restrict unnecessary communication between departments.
#Set up a dedicated server for shared access.
#Test whether the network was working as expected.

3.Network setup

I created four separate networks for the office

#Departments HR IT ART SERVER

VLAN 10 20 30 40

Network:

192.168.10.0/24 HR

192.168.20.0/24 IT

192.168.30.0/24 ART

192.168.40.0/24 SERVER

The setup includes:

One Cisco 2911 router

One Cisco 2960 switch

Six PCs across three departments

One dedicated server

4. What i Configured

VLANs

I created separate VLANs for HR, IT, ART and the Server network to keep their network traffic logically separated.

DHCP

I configured DHCP pools for HR, IT and ART so that client PCs could receive their IP addresses automatically.

Inter-VLAN Routing

I used router-on-a-stick configuration to enable communication between VLANs through the router.

Server

I configured the server with a static IP address (192.168.40.10) and enabled its HTTP service.

Access Control Lists (ACLs)

I configured ACLs on the router to control communication between the department networks and allow access to the server network.

5. Testing the Network

After configuring the network, I tested connectivity from the HR, IT and ART computers.

I checked whether:

Each department could reach the server.

Communication between different departments was restricted as intended.

I captured screenshots of the configurations and connectivity tests to document the results.

6. Tools Used

Cisco Packet Tracer

Ubuntu Linux

Cisco IOS Command Line Interface (CLI)

7. What I Learned

This project gave me an opportunity to practise network configuration instead of just learning the concepts theoretically.

I got hands-on experience with VLANs, DHCP, IP addressing, router-on-a-stick, ACLs and basic network troubleshooting.

I also learned how different network components work together when building a small office network.
