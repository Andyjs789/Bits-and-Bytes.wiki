# The Network Layer  

## IPv4 Addresses  
- **IP address**  
  - 32-bit long numbers made up of four octets and each octet is normally described in decimal numbers.  
    - Eight bits of data or a single octet can represent all decimal numbers from 0-255.  
  - IP addresses are distributed in large sections to various organizations and companies instead of being determined by hardware vendors. 
    - This means that IP addresses are easier to store data and find. 
      - >EX: IMB owns every IP that has the Number 9 as the first octet, so that means that if an internet router needs to figure out where to send a data packet intended for the IP address 90.0.0.1, that router only has to know that from the first number alone, it needs to start at IBM's router.  
  - IP addresses belong to the networks, NOT to the device attached to the network. 
    - >EX: You're laptop will always have the same MAC address, but it'll have a different IP address depending on where you're connected; your house IP is different than the Starbucks IP.  
- **Dynamic Host Configuration Protocol**  
  - Technology that automatically assigns an IP address to a new device. 
    - An IP address assigned this way is known as a dynamic IP address.  
- **Static IP Address**  
  - IP address is configured on a node manually. 
Static IP addresses are reserved for servers and network devices, while dynamic IP addresses are reserved for clients.  

## IPv4 Datagram and Encapsulation  
Just like all the data packets at the ethernet layer have a specific name. Ethernet frames. So do packets at the network layer. Under the IP protocol, a packet is usually referred to as an IP datagram.  
- **IP Datagram**  
  - A highly structured series of fields that are strictly defined  
  - Two primary sections of an IP datagram:
    - **Header**  
![main-qimg-764ea9780380d205ecc58ec8f96760c1](https://user-images.githubusercontent.com/123623728/234742397-daf6801a-1a48-4f02-aca1-624dcbad25d6.png)
    - 0-4 The first field is four bits and indicates what version of Internet Protocol (IP) is being used.  
    - 4-8 The next four bit field declares how long the entire header is. This is almost always 20 bytes in length, when dealing with IPv4. 
    - 8-16 **Service type field** 
      - These 8 bits can be used to specify details about quality of service (QoS) technologies. 
        - There are services that allow routers to make decisions about which IP datagram maybe more important than others and that's why QoS is important. 
    - 16-31 **Total Length**  
      - Used to Indicate the total length of the IP datagram it's attached to.  
    - 0-16 ** Identification**  
      - Used to group messages together and indicates the size of an individual datagram.  
      - The maximum size of a single datagram is the largest number you can represent with 16 bits, 65,535. 
        - If it's larger, the IP layer needs to split this data into individual packets. 
          - When this happens, the identification field is used so that the receiving end understands that every packet with the same value in that field is part of the same transmission.  
    - 16-19 **Flags**  
      - Used to indicate if a datagram is allowed to be fragmented or to indicate that the datagram has already been fragmented.    
        - **Fragmentation**  
          - The process of taking a single IP datagram and splitting it up into several smaller datagrams.  
        - Most networks operate wit the similar settings in terms of what size and IP datagram is allowed to be, but sometimes when crossing from one network that allows a larger size data gram to one that only allows a smaller amount, it needs to be fragmented. 
    - 19-31 **Fragmentation Offset**  
      - Contains values used by the receiving end to take all the parts of a fragmented packet and puts them back together in the correct order. It makes sure that if the data is fragmented that they all get back together in order. 
    - 0-8 **Time to Live (TTL)**  
      - This field indicates how many router hops a datagram can traverse before it's thrown away. 
        - Every time a datagram reaches a new router, the value of the TTL reduces by one. When it hits zero it is thrown away. 
        - The purpose of this field is to make sure that there's no miss configuration in routing that causes an endless loop. 
          - >EX: The datagram goes to router A and then B, but then thinks it's next destination is A then it keeps going in that loop. With the TTL, the endless loop is not possible.  
    - 8-16 **Protocol**  
      - Contains data about what transports layer protocol is being used. 
        -  The most common transport layer protocols are TCP and UDP. 
    - 16-31 **Header Checksum**  
      - It checks some of the content of the entire IP datagram header. It functions very much like the ethernet checksum field. 
        - Since the TTL field has to be re computed at every router, the check some field necessarily changes too. 
    - 0-31 **Source IP Address**  Self explanatory 
    - 0-31 **Destination IP Address**  Self explanatory  
    - 0-20 **Options**  
      - This is an optional field and is used to set specific characteristics for data grams primarily used for testing purposes. The option field is both optional and variable in length. 
    - 20-31 **Padding**  
      - Always follows after the option field; it is just a series of zeroes used to ensure the header is the correct total size because the option field could change the variable in length.  
Within the Ethernet frame breakdown, there is a section called the data payload section. This is exactly what the IP datagram is and this process is known as **encapsulation**. 
  - The entire contents of an IP datagram are encapsulation as the payload of an ethernet frame. 
    - The IP datagram also has a *payload*
      - The contents of this payload is the entirety of a TCP or UDP packet.  

# IPv4 Address Classes  
  - IP addresses can be split into two sections:
    - Network ID and Host ID
      - >EX IP Address: 9.100.100.100 The first octet (9) is the Network ID and the rest is the Host ID. 
  - Address Class system 
    - A way of defining how the global IPO address space is split up. 
    - There are 3 classes and each represents a network of vastly different size. 
      - **Class A**   
        - The first octet is the Network ID and the rest is the Host ID
        - Size: 2^24th or almost 17 million individual addresses. 
        - Left-most bit: 0XXX
      - **Class B**  
        - The first TWO octets are the Network ID and the remaining two are the Host ID
          - Size: 2^16th 
          - Left-most bit: 10XX 
      - **Class C**  
        - The first THREE octets are the Network ID and the remaining one is the Host ID.  
          - Size: 2^8th
        - Left-most bit: 110X
Remember each octet in an IP address is eight bits, which means each octet can take a value between zero and 255. 
  - If the first bit has to be a Zero, as it is with the **A class**, the possible values for the first octet are 0-127. (EX: 127.255.255.255)
  - The first bit for **B Class** would be values from 128 through 191.
  - The first bit for **C Class** would be values from 192 through 223. 
There are two more classes, but these classes are not as important to everyone. 
  - **Class D**  
    - This is used for multicasting which is how a single IP datagram can be sent to an entire network at once. 
    - Left-most bit: 1110 
    - The first bit for D Class would be values from 224-239  
  - **Class E**  
    - The remaining 240-255 and is used mainly for testing purposes.  

# Address Resolution Protocol (ARP)  
- **ARP** 
  - A protocol used to discover the hardware address of a node with a certain IP address. 
    - Once an IP datagram is fully formed, it needs to be encapsulated inside an Ethernet frame. This means that the transmitting device needs a destination MAC address to complete the Ethernet frame header. Almost all network connected devices will retain a local ARP table. 
      - **ARP Table** 
        - A list of IP addresses and the MAC addresses associated with them. 
          - >EX: Let's say we want to send some data to the IP address 10.20.30.40. It might be the case that this destination doesn't have an entry in the ARP table. 
When this happens, the node that wants to send data sends a **broadcast ARP** message to the MAC Broadcast address, which is all Fs. These kinds of broadcast ARP messages are delivered to all computers on the local network. When the network interface that's been assigned an IP of 10.20.30.40 receives this ARP broadcast, it sends back what's known as an **ARP response**. This response message will contain the MAC address for the network interface in question.  
        - ARP table entries expire after a short amount of time to ensure changes in the network are accounted for. 
    
# Subnetting  
- **Subnetting**
  - Splitting up a large network into many individual smaller subnetworks or subnets.  
- **Gateway router**  
  - Specifically serves as the entry and exit path to a certain network. 
    - Once the packet gets to the gateway router, that router is now responsible for getting that data to the proper system by looking at the host ID. 
      - Each individual subnets will have their own gateway router's serving as the enter and exit point for each subnet. 
    - Contrast to core internet routers, which might only speak to other core routers.  

## Subnet Masks  
  - **Subnet ID**  
    - >EX Network ID: 10.0.1.10; Network ID: 10.0 and Host ID: 10 and Subnet ID: 1  
  - **Subnet Mask**  
    - A subnet mask is a 32-bit number created by setting host bits to all 0s and setting network bits to all 1s.   
    - Subnet mask has two sections
      - The beginning part, which is the mask itself, is a string of ones. Just zeros come after this. 
      - The subnet mask, which is the part of the number with all the ones, tells us what we can ignore when computing a host ID.  The part with all the zeros tells us what to keep. 
        - EX: IP Address 9.100.100.100
          - IP Address in Binary: 9 = 0000 1001,  100 = 0110 0100 
            - The number 9 in binary is 1001, but it needs 8 bits, so the 0's in front take care of that. 
          - Subnet Mask in Binary: 1111 1111. 1111 1111. 1111 1111. 0000 0000 
            - The 0's are the ones we keep because it is the host ID. 
            - All the 1's are to tell the router what part of an IP Address is the subnet ID. 
      - The size of a subnet is entirely defined by it's subnet mask. 
        - A single eight-bit number can represent 256 different numbers (0-255)
          - But for a subnet normally the numbers 0 and 255 aren't used for a host, so technically the numbers will be 1-254, but the space for host ID's is still 256 because there is still a chance the numbers can be between 0-255. 
            - >EX Subnet mask of 255.255.255.224 would be 11111111.11111111.11111111.11100000, This would translate to 27 ones and five zeros. If the IP address is 9.100.100.100 with that same subnet mask, the short hand way of writing it would be 9.100.100.100/27.  

## Basic Binary Math  
- Binary is base 2 
- Decimals are base 10
- Counting in Binary: 
  - 1 = 1, 2 = 1 0, 3 = 1 1, 4 = 1 0 0, 5 = 1 0 1, 6 = 1 1 0, 7 = 1 1 1 
- A small trick to figure out how many decimal numbers can be represented by a certain number of bits is by using the bits as an exponent in the binary base 2. 
  - >EX: 8bit = 2^8 = 256, 4bit = 2^4 = 16, 16bit = 2^16 = 65,536 
- Addition in binary and decimals is known as an operator. 
  - Two of the most important operators are **OR** and **AND**  
    - In computer logic, a 1 is true and 0 is false. 
      - The way the **OR** operator works is you look at each digit and if either of them is true, the result is true. 
        - >EX: X OR Y = Z. If either X or Y is true, then Z is true; otherwise it's false. 
          - >EX: 1 OR 0 = 1, but 0 OR 0 = 0
            - If it's 1 OR 0 then it's 1 because if it's either of them it's "true" which is defined by "1."  
      - The way the **AND** operator works is it returns true if both values are true.  
        - >EX: 1 AND 1 = 1, but 1 AND 0 = 0 because they have to both be true in order for the totality to be true. 
A Subnet mask is a way for a computer to use **AND** operators to determine if an IP address exists on the same network. 

## Classless inter-domain routing (CIDR)  
- Class A = 8bit which can host over 16 million 
- Class B = 16bit which can host 65,534 
- Class C = 24bit which can host 254 
CIDR comes into play because when a business needs more than class C but doesn't need the amount class B provides. 
- It expands on the concept of subnetting by using subnet masks to demarcate networks. 
  - **Demarcate** 
    - To set something off 
  - **Demarcation point**  
    - To describe where one network or system ends and another begins. 
- We rely on a network ID, subnet ID, and host ID to deliver an IP datagram to the correct location. With CIDR, the network ID and subnet ID are combined into one. 
  - CIDR abandons the concept of address classes entirely, allowing an address to be defined by only two individual IDs. 
    - >EX: 9.100.100.100 with a net mask of 255.255.255.0. (9.100.100.100/24) Therefore, we no longer care about the address class of this IP, all we need is what the network mas tells us to determine the network ID. 9.100.100. The HOST ID remains the same. CIDR allows for networks themselves to be differing sizes. 

# Routing  
- **Router**
  - A network device that forwards traffic depending on the destination address of that traffic. 
  - Basic routing steps  
    - A router receives a packet of data on one of its interfaces.
    - The router examines the destination IP of this packet
    - The router then looks up the destination network of this IP in its routing table
    - The router forwards that out through the interface that's closest to the remote network as determined by additional info within the routing table.  
Routers inspect the destination IP, look at their routing table to determine which path is the quickest and forwards that packet along the path.  

## Routing Tables  
The most basic routing tables have four columns. 
- **Destination Network** 
  - This column would contain a row for each network that the router knows about. 
    - The IP address and subnet mask you want to create a route for
    - The router has a definition for a network and therefore knows what IP addresses might live on that network. 
- **Next Hop**  
  - The IP address of the next router that should receive data intended for the destination networking question or this could just state the network is directly connected and that there aren't any additional hops needed. 
- **Total Hops**  
  - There will be a lot of different paths to go from point A to point B and routers always try to take the shortest path. 
    - Lots of variables like traffic congestions, new routers, links going down can happen. 
  - The total amount of hops the data can go through before being discarded. 
- **Interface**  
  - The router has to know which of its interfaces it should forward traffic, matching the destination network.
  - Routers typically use Ethernet interfaces to connect to other devices on the same network, such as eth0 or eth1, and serial interfaces to connect to outside wide area networks WANs. The routing table lists the inbound network interface, also known as the outgoing interface, that the device should use when forwarding the packet to the next hop. 

## Interior Gateway Protocols  
- **Routing Protocols**  
  - Special protocols that routers use to speak to each other in order to share what information they might have. 
    - Essentially helps a router on one side of the planet get to the other following the best path from the information gathered. 
  - Routing protocols fall into two categories:
    - **Interior gateway protocols** 
      - Used by routers to share information within a single autonomous system. 
        - The routers use this protocol to exchange information about IP routes
      - Split into two categories: 
        - **Link state routing protocols** 
          - Each router advertises the state of the link of each of its interfaces. They share every detail with every other router that's on the autonomous system. They then use that mass amount of data to create a more complicated algorithm to find the fastest way to the destination. 
        - **Distance-vector protocols** 
          - An older standard that takes its routing table and sends it to every neighboring router which is every router directly connected to it. The routing table is also known as a list which is also known as a *vector*, hence the name. 
            - >EX: Router A wants to go to Network X. It will take 4 hops, but Router B is only two hops away and Router A sees that. Even with the extra hop, Router A knows that if it takes the route with Router B, it will be shorter by one hop. 
    - **Exterior gateway protocols** 
      - Are used for the exchange of information between independent autonomous systems. 
      - It is used to find network path information between different networks. It is commonly used in the internet to exchange routing table information between two neighbor gateway hosts (each with its own router) in a network of autonomous systems.  

## Exterior Gateways, Autonomous systems, and the IANA  
Routers use exterior gateway protocols when they need to share information across different organizations (other autonomous  systems). 
At the highest levels, core internet routers need to know about autonomous systems in order to properly forward traffic. Since autonomous systems are known and defined collections of networks, getting data to the edge router of an autonomous system is the number one goal of core internet routers. 
  - **Edge routers**  
    - Edge routers are located at the boundaries of a network and distribute packets across multiple networks, keeping communication flowing between several networks. Whereas, the core router operates on the same network and transfers large amounts of data at top speed.
- **Internet Assigned Numbers Authority (IANA)**  
  - An administrative function of the Internet that keeps track of IP addresses, domain names, Autonomous system number (ASN),  and protocol parameter identifiers that are used by Internet standards. 
    - **ASN** 
      - Numbers assigned to individual autonomous systems. 
        - They are a 32bit number but they go by a single decimal number. 
          - >EX: IP: 9.100.100.100 opposed to AS19604 
    - **Three Categories of Ports** 
      - Given the number of ports available, they have been divided into three categories by the Internet Assigned Numbers Authority (IANA): System Ports, User Ports, and Ephemeral Ports. 

        -System Ports are identified as ports 1 through 1023. System ports are reserved for common applications like FTP (port 21) and Telnet over TLS/SSL (port 992). Many still are not assigned. Note: Modern operating systems do not use system ports for outbound traffic. 

        - User Ports are identified as ports 1024 through 49151. Vendors register user ports for their specific server applications. The IANA has officially registered some but not all of them. 

        - Ephemeral Ports (Dynamic or Private Ports) are identified as ports 49152 through 65535. Ephemeral ports are used as temporary ports for private transfers. Only clients use ephemeral ports. 

## Non-Routable Address Space  
The primary three ranges of non-routable address space are 10.0.0.0/8, 172.16.0.0/12, and 192.168.0.0/16. These ranges are free for anyone to use for their internal networks. It should be called out that interior gateway protocols will route these address spaces so they're are appropriate for use within an autonomous system, but exterior gateway protocols will not. 

# The Transport Layer  
The transport layer has the ability to multiplex and demultiplex, which sets this layer apart from all the others. 
- **Multiplex**  
  - A method used by networks to consolidate multiple signals -- digital or analog -- into a single composite signal that is transported over a common medium, such as a fiber optic cable or radio wave.
- **Demultiplexing** 
  - A process reconverting a signal containing multiple analog or digital signal streams back into the original separate and unrelated signals.  
![image](https://github.com/Andyjs789/Bits-and-Bytes/assets/123623728/4837c077-6b7e-4a33-8f22-d950a0301ef6)  

This is all done by ports. 
- **Port** 
  - A 16-bit number that's used to direct traffic to specific services running on a networked computer. 
    - Server and Clients. 
      - Server is waiting to be asked for data and a Client is a program that is requesting this data.  
- **NOTE**
  - The traditional ports for http or undecrypted web traffic is ports 80. 
    - Ports are denoted with a colon after the IP address. 
      - >EX: 10.1.1.100:80
        - This is known as a **Socket address or Socket Number**  \
          - Once a TCP segment tells a service to listen for requests through a port, that listening port becomes a "socket." A **Socket** is an active port. 

## Dissection of a TCP Segment  
TCP is a protocol that is super reliant on acknowledgments. 
- Just like how an Ethernet frame encapsulates an IP datagram, an IPO datagram encapsulates a TCP segment. 
  - The Ethernet frame has a payload section which is just the IP datagram.
    - The IP datagram has a payload section which is the TCP segment.  
- **TCP Segment**
  - Made up of a TCP header and a data section. 
    - The data section is just another payload section where the application layer places its data. 
    - The TCP header is split into lots of fields containing lots of information.
![image](https://github.com/Andyjs789/Bits-and-Bytes/assets/123623728/fcc1c29a-1c1c-49c7-a0c3-678861de4684)  
- **Source Port** 
  - A high-numbered port chosen from a special section of ports known as ephemeral ports. 
    - Required to keep lots of outgoing connections separate. 
      - Helps to make sure that when we send out data for a website, the data goes back to who requested it. 
        - >EX: Requesting to access Facebook goes back to Google Chrome instead of Microsoft Word Processor. 
- **Destination Port**
  - The port of the service the traffic is intended for. 
    - Ports from 0-1023
- **Sequence Number** 
  - A 32-bit number that's used to keep track of where in a sequence of TCP segments this one is expected to be. It's used to keep track of which segment out of many, is the segment that needs to be there. 
- **The Acknowledgment number**
  - The number of the next expected segment. 
    - >EX: This is segment 1, expect segment 2. 
- **Data Offset Field**
  - A 4-bit number that communicates how long the TCP header for this segment is. 
    - This is so that the receiving network device understands where the actual data payload begins. 
- **TCP Control Flags**
  - Flags indicate a particular connection state, provide some additional helpful information for troubleshooting purposes, or handle control of a specific connection. Flags are also called control bits.
    - SYN, URG, ACK, PSH, FIN, and RST 
- **TCP Window** 
  - Specifies the range of sequence numbers that might be sent before an acknowledgment is required. 
    - This is done in order to make sure that all the expected data is actually being received, and that the sending device doesn't waste time sending data that isn't being received. 
- **Checksum**
  - Operates just like the checksum fields at the IP and Ethernet level. 
    - Once all of a segment has been ingested by recipient, the checksum is calculated across the entire segment and is compared with the checksum in the header to make sure there was no data lost or corrupted. 
- **Urgent Pointer**
  - Used in conjunction with one of the TCP control flags to point out particular segments that might be more important than others. 
    - Not really popular, and most likely will not find in modern networking. 
- **Options**
  - Rarely used, but sometimes used for more complicated flow control protocols. 
- **Padding** 
  - A sequence of zeroes to ensure that the data payload section begins at the expected location. 

## TCP Control Flags and the Three-way Handshake  
### 6 TCP Control Flags  
This is the way TCP establishes a connection. 
This isn't necessarily in the same order of how frequently they're sent or how important they are. 
- **URG (Urgent)** 
  - This indicates that this segment is considered urgent and that the urgent pointer field has more data about this. This feature of TCP isn't normally seen. 
- **ACK (Acknowledge)**  
  - An ACK packet is any TCP packet that acknowledges receiving a message or series of packets.  
- **PSH (Push)** 
  - The transmitting device wants the receiving device to push the buffering data immediately. 
    - **Buffer** 
     - A computing technique where a certain amount of data is held somewhere before being sent somewhere else. It's used to send large chunks of data more efficiently. By keeping some amount of data in a buffer, TCP can deliver more important sets of data. 
- **RST (Reset)** 
  - This means that one of the sides in a TCP connection hasn't been able to properly recover from a series of missing or malformed segments. It's a way for one of the partners in a TCP connection to tell the other that the data isn't making sense and to reset. 
- **SYN (Synchronize)** 
  - It's used when first establishing a TCP connection and making sure the receiving end knows to examine the sequence number field. 
- **FIN (Finish)** 
  - This means the transmitting computer doesn't have any more data to send and the connection can be closed. 
- **Three Way Handshake** 
![image](https://github.com/Andyjs789/Bits-and-Bytes/assets/123623728/0aaa3140-2760-4959-a474-887b5461c488)  
  - Once the three-way handshake is complete, the TCP connection is established. Now, both computers are free to send whatever data they want. 
  - Once one of the devices in the TCP connection is ready to close, it will start the *four-way handshake*.  
![image](https://github.com/Andyjs789/Bits-and-Bytes/assets/123623728/ff06b630-2990-4629-b584-cfaf14fcf3b0)  
Technically the connection can stay open with only one side (Simplex mode) but this isn't very common. 

## TCP Socket States  
- **Socket**
  - The instantiation of an endpoint in a potential TCP connection. 
    - **Instantiation** 
      - The actual implementation of something defined elsewhere. 
    - You can send traffic to any ports you want, but you're only going to get a response if a program has opened a socket on that port. 
    - TCP sockets can exist in a lot of states:
      - **LISTEN**
        - Listen means that a TCP socket is ready and listening for incoming connections. 
          - You'd see this on the server side only. 
      - **SYN_SENT** 
        - A synchronization request has been sent, but the connection hasn't been established yet. 
          - You'd only see this on the client side. 
      - **SYN_RECEIVED** 
        - This means that a socket previously in a LISTEN state has received a synchronization request and sent a SYN/ACK back, but it hasn't received the final ACK from the client. 
      - **ESTABLISHED** 
        - The TCP connection is in working order and both sides are free to send each other data. 
All the following sockets will be seen by both the Server and Client sides. 
      - **FIN_WAIT** 
        - This means that a FIN has been sent but the corresponding ACK from the other end hasn't been received yet. 
      - **CLOSE_WAIT** 
        - This means that the connection has been closed at the TCP layer, but that the application that opened the socket hasn't released its hold on the socket yet. 
      - **CLOSED** 
        - This means that the connection has been fully terminated and that no further communication is possible. 
>NOTE: When troubleshooting issues at the TCP layer, make sure you check out the exact socket state definitions for the systems you're working with. 

## Connection-oriented and Connectionless Protocols 
- **Connection-oriented protocol** 
  - Establishes a connection, and uses this to ensure that all data has been properly transmitted. 
    - A connection at the transport layer implies that every segment of data sent is acknowledged, this way both ends of the connection always know which bits of data have definitely been delivered to the other side and which haven't. 
      - Connection-oriented protocols are important because if a single bit is missing, the data becomes incomprehensible by the receiving end. 
        - Remember that bit is just an electrical signal within a certain voltage range. 
          - There are lots of variables that can disrupt a signal.
            - Pure congestion, construction company cut a cable, power outages, etc...
              - Our protocols at lower levels of our network model like IP and Ethernet use check sums to ensure that all the data they received was correct. 
    - Resending data is all up to the Transport layer protocol.
      - TCP determines when to resend the data. Since TCP expects an ACK for every bit of data it sends, it's in the best position to know what data successfully got delivered and can make the decision to resend a segment if needed. 
        - This is why Sequence numbers are important, the segments may not come in order, but the sequence number field makes sure they get back in order. 
  - Although there is a lot of overhead with connection-oriented protocols like TCP, all the extra traffic is important, and the connection-oriented protocols are used to make sure that every piece of data absolutely makes it to its destination. 
- **Connectionless Protocol** 
  - Most common connectionless protocols is User Datagram Protocol (UDP) 
    - **UDP (User Datagram Protocol)** 
      - UDP does not rely on connections and it doesn't support the concept of ACK. With UDP, you just set a destination port and send the packet. Normally for DNS lookups or video playback. 
        - >EX: Streaming. Sometimes the videos will be missing frames but it's not really that important as long as majority of the data makes it through. 

## Firewalls  
- **Firewall** 
  - A device that blocks traffic that meets certain criteria. 
  - They are most commonly used at the transportation layer. 
    - Firewalls that operate at the transportation layer will have a configuration that enables them to block traffic to certain ports while allowing traffic to other ports. 

# Application Layer  
**Web Browsers and Web Servers** 
- **Web Browsers**
  - Chrome, Safari, Firefox, etc.. 
- **Web Servers** 
  - Microsoft IS, Apache, NGINX, etc.. 
They all need to speak the same protocol. This way no matter which browser you're using, you'd still be able to speak to any server. 
For web traffic, the application layer protocol is known as HTTP.
- All of these different web browsers and web servers have to communicate using the same HTTP protocol specification in order to ensure correct data exchanges. 

## The Application Layer and the OSI Model  
**Open Systems Interconnection model (OSI)**  
- It's often used in academic settings or by various network certification organizations. 
- Has 7 layers instead of 5, adding two in between the Application layer and Transports layer. 
  - **Presentation** 
    - Responsible for making sure that the unencapsulated application layer data is able to be understood by the application in question. 
      - >EX: Suppose one device understands ASCII code and another device understands EBCDIC code. In that case, the data must be translated into a code that the recipient understands to determine what data has been sent. The presentation layer is responsible for translating ASCII codes to EBCDIC or vice versa.
  - **Session** 
    - The session layer creates communication channels, called sessions, between devices. It is responsible for opening sessions, ensuring they remain open and functional while data is being transferred, and closing them when communication ends.  

## All the Layers Working in Unison  

![image](https://github.com/Andyjs789/Bits-and-Bytes/assets/123623728/fcb54f79-deec-46af-8404-86cbe02b4c29)  

- The Ethernet Frame holds the IP Datagram which holds the TCP.
- This get's sent to Router A through the destination being Router A.
- Once it reaches Router A, the Ethernet Frame is opened to double check all the information and the checksum is initiated to make sure all the data came through. 
  - The Ethernet frame is discarded here. 
- The IP datagram will initiate checksum, then be used to lower the TTL (How many jumps until it reaches its destination). 
  - The IP datagram re-calculates itself with the new TTL in mind and the new destination to Router B. 
- Router A looks at it's ARP table and when it sees it has an entry to Router B through it's IP address, it constructs another - Ethernet Datagram where the Destination Address will be going to Router B and Router A will be the Source. 
  - The IP and TCP are encapsulated into the Ethernet Datagram and gets transferred to Network B and is received by Router B. 
- Router B performs all the same checks (match checksum, recognize address destination), the Ethernet datagram will be discarded.
- The IP datagram will then deplete another TTL and finds the final computers IP address (through the Destination IP Address step) is within a locally connected network and recalculate its checksum. 
  - An Ethernet Datagram will be formed where the destination is the computers IP Address and the source is Router B. 
This is all for one TCP segment containing a SYN flag from one computer to a second one where now, the receiving computer would need to send an ACK back. 

## Module 3 Glossary

**ACK flag**: One of the TCP control flags. ACK is short for acknowledge. A value of one in this field means that the acknowledgment number field should be examined

**Acknowledgement number**: The number of the next expected segment in a TCP sequence

**Application layer**: The layer that allows network applications to communicate in a way they understand

**Application layer payload**: The entire contents of whatever data applications want to send to each other

**CLOSE**: A connection state that indicates that the connection has been fully terminated, and that no further communication is possible

**CLOSE_WAIT**: A connection state that indicates that the connection has been closed at the TCP layer, but that the application that opened the socket hasn't released its hold on the socket yet

**Connection-oriented protocol**: A data-transmission protocol that establishes a connection at the transport layer, and uses this to ensure that all data has been properly transmitted

**Connectionless protocol**: A data-transmission protocol that allows data to be exchanged without an established connection at the transport layer. The most common of these is known as UDP, or User Datagram Protocol

**Data offset field**: The number of the next expected segment in a TCP packet/datagram

**Demultiplexing**: Taking traffic that's all aimed at the same node and delivering it to the proper receiving service

**Destination port**: The port of the service the TCP packet is intended for

**ESTABLISHED**: Status indicating that the TCP connection is in working order, and both sides are free to send each other data

**FIN**: One of the TCP control flags. FIN is short for finish. When this flag is set to one, it means the transmitting computer doesn't have any more data to send and the connection can be closed  

**FIN_WAIT**: A TCP socket state indicating that a FIN has been sent, but the corresponding ACK from the other end hasn't been received yet

**Firewall**: It is a device that blocks or allows traffic based on established rules 

**FTP**: An older method used for transferring files from one computer to another, but you still see it in use today

**Handshake**: A way for two devices to ensure that they're speaking the same protocol and will be able to understand each other

**Instantiation**: The actual implementation of something defined elsewhere

**Listen**: It means that a TCP socket is ready and listening for incoming connections

**Multiplexing**: It means that nodes on the network have the ability to direct traffic toward many different receiving services

**Options field**: It is sometimes used for more complicated flow control protocols

**Port**: It is a 16-bit number that's used to direct traffic to specific services running on a networked computer

**Presentation layer**: It is responsible for making sure that the unencapsulated application layer data is actually able to be understood by the application in question

**PSH flag**: One of the TCP control flags. PSH is short for push. This flag means that the transmitting device wants the receiving device to push currently- buffered data to the application on the receiving end as soon as possible

**RST flag**: One of the TCP control flags. RST is short for reset. This flag means that one of the sides in a TCP connection hasn't been able to properly recover from a series of missing or malformed segments

**Sequence number**: A 32-bit number that's used to keep track of where in a sequence of TCP segments this one is expected to be

**Server or Service**: A program running on a computer waiting to be asked for data

**Session layer**: The network layer responsible for facilitating the communication between actual applications and the transport layer

**Socket**: The instantiation of an endpoint in a potential TCP connection

**Source port**: A high numbered port chosen from a special section of ports known as ephemeral ports

**SYN flag**: One of the TCP flags. SYN stands for synchronize. This flag is used when first establishing a TCP connection and make sure the receiving end knows to examine the sequence number field

**SYN_RECEIVED**: A TCP socket state that means that a socket previously in a listener state, has received a synchronization request and sent a SYN_ACK back

**SYN_SENT**: A TCP socket state that means that a synchronization request has been sent, but the connection hasn't been established yet

**TCP checksum**: A mechanism that makes sure that no data is lost or corrupted during a transfer 

**TCP segment**: A payload section of an IP datagram made up of a TCP header and a data section

**TCP window**: The range of sequence numbers that might be sent before an acknowledgement is required

**URG flag**: One of the TCP control flags. URG is short for urgent. A value of one here indicates that the segment is considered urgent and that the urgent pointer field has more data about this

**Urgent pointer field**: A field used in conjunction with one of the TCP control flags to point out particular segments that might be more important than others 

