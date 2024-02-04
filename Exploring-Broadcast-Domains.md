## Lab Summary 
In this lab I practiced pinging another computer on the same LAN and an IP address on a remote network and understanding how source/destination information in a packet header can change when it leaves the LAN.

## Lab Questions

- ### Make sure you understand ARP - ARP review
    Address resolution protocol (ARP) links a MAC address on a system to it's IP address, it also stores this information in the ARP cache so that it can be referenced in the future and not slow down the network.
    
- ### How to capture a packet and look through network traffic. 
    Wireshark is the program used to capture all network traffic/packets that are inbound/outbound on a computers network interface. In Wireshark one can start a capture which will start logging all of the packets and can give detail information when individual packets are clicked on. It also provides a way to filter by different types of network protocols such as ARP or ICMP.

## Commands

getmac - on Windows systems this will display the MAC address of the computer.