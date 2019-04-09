# TCP Servers

## TCP (Transmission Control Protocol) Explained
### What TCP Does
* The function of TCP is to control the transfer of data such that it is reliable.
* Data is transmitted in packets and are reassembled once they reach the destination to give back the original data. 
* Transmission of data on a network is done in layers, each protocol on one layer doing something complementary with what the others are doing.
* This set of layers is called a protocol stack.
* In one stack, you can have HTTP - TCP - IP - WiFi. This means that when, for example, a computer is accessing a web page, it uses the HTTP protocol to get the web page in HTML, TCP controls the transmission, IP the channeling on the network (e.g the Internet), and WiFi the transmission on the local area network. 

### How TCP Works 
* TCP labels its packets such that they are numbered. 
* It also makes sure they have a deadline to reach the destination (which is a duration of several hundred milliseconds called time-out)
* 

### TCP Addressing 
* While IP has a complete mechanism for addressing known as IP addresses, TCP has no such elaborate addressing system. It does not need one.
* It only uses numbers provided by the device it is working on to identify where it is receiving and sending packets for which service. These numbers are called ports.
* 