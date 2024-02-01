## Lab Summary 

In this lab I learned how to clear the arp cache on a computer and then capture/analyze ARP (address resolution protocol) packets to see how devices identify each other using layer 2 and 3 of the OSI model. 

## Lab Questions

- ### How to dump your arp cache in linux
    Open a terminal and depending on the version of linux commands will differ. On newer versions the command _ip -s -s neigh flush all_   will flush every entry in the arp cache. On older versions one can use the _arp_ command, but this only allows for one IP address to be cleared at a time. With this command, one lists the cache with the _-n_ flag and can remove an address like _-d_. Example: arp -d 192.168.3.50

## Useful Information

Layer 2 - MAC addresses <br>
Layer 3 - IP addresses <br>


## Commands

- ### Windows 

    arp -d  -  This will dump the arp cache although it may require administrator privileges.

- ### MacOS
    arp -ad  -   The _-ad_ will delete all entries in the arp table, requires elevated privileges (sudo arp -ad). <br>
    ifconfig  -  essentially the same thing as the _ipconfig_ command.


