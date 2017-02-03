# Basics

##Ethernet  
**[Ethernet](https://de.wikipedia.org/wiki/Ethernet)** is a communication protocol at the physical and the data link layer. It is defined for use in a network with multiple participants who can communicate with each other. Therefore every participant in the network has a unique address, the so called [MAC](https://de.wikipedia.org/wiki/MAC-Adresse) (Media-Access-Control) address. Note that a PC can have more than one MAC, as it can have multiple LAN or WLAN devices.   
A MAC address is 6 bytes long to provide enough addres combinations for all devices in the world. To ensure that there are not two devices existing with the same MAC address, the first three bytes are assinged to the device producer and the prodution company ensures for its produced devices unique MAC addresses with the other three bytes.   

Every Ethernet message broadcaster to the network starts with the destination MAC address (to which participant in the network the message shall go) followed by the address where the message is from (which is the device that is sending the message at this moment). Then comes the data, that is supposed to be transmitted and at the end a CRC which ensures integrity of the data. We could now use this abd put data inside the Ethernet data frame to communicate. In practice additional higher level protocols are defined (e.g. for the Internet) which are placed within the data frame, e. g. IP and TCP.    

FYI: As mentioned at the gbeginning, Ethernet defines rules for communicaiton on physical layer, which means it also defines rules for the HW, CAbles, etc which can be used for Ethernet.

##IP

##TCP


Aufbau einer Ethernet TCP IP nachricht (Vereinfacht und nicht ganz vollständig):
![](https://github.com/myhamidi/Pictures/blob/master/Eth-IP-TCP.png)


Snapshot einer Nachricht aufgenommen mit WireShark:
![](https://github.com/myhamidi/Pictures/blob/master/WireShark%20Protocol%20Snapshot.png)

PS: The information given here are simplified and not complete to get the basic understanding how the protocols work