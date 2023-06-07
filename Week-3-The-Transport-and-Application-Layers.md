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

