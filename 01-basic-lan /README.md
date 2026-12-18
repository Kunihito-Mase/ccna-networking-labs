Lab 01 - Basic LAN and MAC Address Learning

## Objective
Build a simple Local Area Network (LAN) using one Cisco 2960 switch and PCs in Cisco Packet Tracer.

## Network Configuration
PC1: 192.168.10.10 / 24
PC2: 192.168.10.20 / 24

## Switch Configuration
enable 
conf t
hostname SW1
no ip domain-lookup
int range F0/1,F0/2
switchport mode access
no shut 
exit

## Verification 
show mac address-table
show int status

## Results
Both switch ports were connected
Both ports operated at 100 Mbps, full duplex
The switch dynamically learned both PC MAC addresses.
Both devices belonged to VLAN 1.

# What I learned
How a Layer 2 switch learns MAC addresses dynamically.
How to configure switch access ports
How to verify interface status using Cisco IOS commands
