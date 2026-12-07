# office-network-security
Design and implementation of a VLAN-based office network and using cisco packet tracer, inter-VLAN routing, DHCP, and ACL based security
# Small Office Network Design and Security Implementation

A hands-on networking project built using Cisco Packet Tracer.

## About

I wanted to get a better understanding of how office networks are designed and secured, so I built a small office network with separate departments, a dedicated server and controlled network communication.

This project helped me practise networking concepts through actual configuration and testing.

## Network Overview

The network has four separate VLANs:

| Department | VLAN | Subnet |
|---|---:|---|
| HR | 10 | 192.168.10.0/24 |
| IT | 20 | 192.168.20.0/24 |
| ART | 30 | 192.168.30.0/24 |
| Server | 40 | 192.168.40.0/24 |

## What I Worked On

- Created and configured VLANs.
- Configured DHCP for automatic IP assignment.
- Implemented inter-VLAN routing using router-on-a-stick.
- Configured Access Control Lists (ACLs).
- Set up a server with a static IP and HTTP service.
- Tested connectivity and network access restrictions.

## Tools Used

- Cisco Packet Tracer
- Ubuntu Linux
- Cisco IOS CLI

## Project Files

- `Office_Network_Security.pkt` – Packet Tracer project.
- `Documentation/` – Project explanation and configuration details.
- `Screenshots/` – Configuration and testing screenshots.

## What I Learned

This project gave me practical experience with VLANs, routing, DHCP, ACLs and basic network troubleshooting. It also helped me understand how network segmentation and access control work together in a small office environment.

---

*Built as a hands-on learning project while exploring networking and cybersecurity.*
