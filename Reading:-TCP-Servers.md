## What is TCP?
TCP (Trasmission Control Protocol) ensures reliable data transmission over networks. 

## What is a protocol?
In the context of networks, a protocol is a set of rules and procedures that govern how the transmission of data is carried out so no matter where you are and what software/hardware you're using, the transmission of data will work the same way.

## TCP & IP
- TCP works with IP in a duo of TCP/IP. 
- The term is used in the network settings of your computer. 
- IP deals with the addressing and forwarding of data packets from the source destination.
- TCP manages reliability of the transmission

## What TCP does
- On the internet, data is transmitted in packets, which are units of data sent independently on the network and reassembled once they reach the destination
- Transmission is done in layers. The set of layers is called the protocol stack
- If TCP is successful... 
  - All packets reach the destination and none are lost
  - There are no delays in the transmission
  - All data packets are reassembled in order

## How TCP works
- Packets are labeled with numbers
- Packets are given a deadline to reach the destination
- For each packet received, the sending device receives a packet acknowledgment
- If a packet hasn't been received, the source sends another copy
- Out of order packets are not acknowledged
- All packets are assembled in order, without holes, and within a predetermined, acceptable delay

## TCP Addressing
- TCP uses device-provided ports to identify where it is receiving and sending packets for which service.

---
Notes from [TCP(Transmission Control Protocol) Explained by Nadeem Unuth](https://www.lifewire.com/tcp-transmission-control-protocol-3426736)