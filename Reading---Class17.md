Transmission Control Protocol (TCP)

TCP is a network transfer protocol used to transfer data across networks. It utilizes packets, which are small parcels of a big set of data which are sent across the network. All packets are required to be sent successfully in order to successfully transfer a full data set. It works in conjunction with IP which deals with the addressing and forwarding of the data and TCP is primarily focused on the actual transmission.  It is responsible for:

- All packets are received at the destination
- There is no delay in transmission
- Packets are properly assembled in order at the destination

In order to do this successfully, TCP numbers it's packets and gives each packet a deadline. Upon receipt, a packet is sent back to the sending device to notify proper transmission. If this acknowledgement isn't received, the sending device knows to send another copy of the packet. Out of order packets are not acknowledged so in this way, all packets can be assembled in order, within an acceptable timeline determined by the deadline.