# Task 3: Networking Basics for DevOps

## Objective
To understand how systems communicate over networks using basic Linux networking commands and to troubleshoot common connectivity issues in a virtualized environment.

---

## Environment
- OS: Linux (RHEL/Ubuntu) running on Oracle VirtualBox
- Tool: Linux Terminal
- Network Mode: NAT (VirtualBox)

---

## Tasks Performed

### 1. Checking IP Address
Command used:
```bash
ip a

## Observation:

The loopback interface (lo) was present by default.

Initially, the system failed to show any external network interface.

After verifying VirtualBox network settings, the interface enp0s3 appeared with a private IP address (192.168.x.x).

## 2. Verifying Network Routing

Command used:

ip route


## Observation:

A default route via the gateway (192.168.0.1) was identified.

This confirmed that the system had a valid route for external network traffic.

## 3. Testing Network Connectivity

Command used:

ping 8.8.8.8


## Observation:

Initial ping attempts failed due to the virtual network adapter not being properly attached.

This helped in understanding that having an IP address alone does not guarantee internet connectivity.

The issue was identified at the virtualization (hardware abstraction) layer.

## 4. Key Troubleshooting Insight

The networking issue was not caused by Linux configuration but by the VirtualBox network adapter being disabled or not attached correctly. Once the adapter was enabled and set to NAT, the system could detect the network interface.

Interview Concepts Covered

DNS: A system that translates domain names into IP addresses.

Ping: Tests network connectivity and reachability using ICMP packets.

TCP vs UDP:

TCP is connection-oriented and reliable.

UDP is connectionless and faster but unreliable.

IP Address: A unique identifier assigned to a device on a network.

Port: A logical endpoint used to identify specific services on a system.

## Final Outcome

This task provided a clear understanding of:

Network interfaces and IP addressing

The importance of default routes

How virtualization affects networking

Real-world troubleshooting of network failures

## Conclusion

The task reinforced that networking issues often occur across multiple layers (virtualization, OS, routing), and effective troubleshooting requires systematic verification at each layer.
