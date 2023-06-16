# Connecting to the Internet  
## POTS and Dial-up  
### Dial-up and Modems  
 
**Public Switched Telephone Network (PSTN) *Aka* Plain Old Telephone Service (POTS)** 
  - Two graduate students at Duke realized that PSTN/POTS were the infrastructure they needed to transmit data over further distances. 
    - They built what is known as Usenet.
**Dial-Up Connection** 
  - Uses POTS for data transfer, and gets its name because the connection is done by actually dialing a phone number. 
**Modems** 
  - Stands for Modulator demodulator
    - They take data that computers can understand and turn them into audible wavelengths that can be transmitted over POTS. 
**Baud rate**
  - A measurement of how many bits can be passed across a phone line a second. 
    - Early modems had very low baud rates. 

## Broadband Connections  
### What is Broadband  
**Broadband** 
  - Broadband has a few definitions 
    - **In terms of Internet Connectivity** 
      - Any connectivity technology that isn't dial-up internet. 
      - Also refers to connections that are always on; this means that they don't have to establish a connection with each use because they are always open. 
By Mid 1990's it had become common for businesses that needed internet access to use various T-carrier technologies. 
  - **T-carrier Technologies** 
    - Originally invented by AT&T in order to transmit multiple phone calls over a single link. 
    - They became the common transmission system because they were so much faster than any dial-up connection.  
  >- One smart photo = 2 Megabytes  
    - 2 Megabytes = 16,777,216 bits  
      - 16,777,216 bits at 14.4 kilobits/sec = 1165 seconds  

### T-Carrier Technologies  
Every individual phone call was made over individual pairs of copper wire before *Transmission System 1*, the first T-carrier specification called T1 for short. 
  - Was able to carry up to 24 simultaneous phone calls across a single piece of twisted pair copper. 
    - Each of the 24 phone channels was capable of transmitting data at 64 kilobits per second, making a single T1 line capable of transmitting data at 1.544 megabits per second. 
  - Over the years, the phrase T1 has come to mean any twisted pair copper connection capable of speeds of 1.544 megabits per second. 
  - T1 was originally suppose to be used to connect different telecom companies. 
  -  More improvements to the T1 line, were made by developing a way of multiple T1s, to act as a single link. AT3 line is 28 T1s all multiplexed, achieving a total throughput speed of 44.736 megabits per second. 

### Digital Subscriber Lines  
The research showed that twisted pair copper used by modern telephone lines was capable of transmitting way more data than what was needed for voice to voice calls. 
  - **Digital Subscriber Lines**  
    - The high-speed internet that you connect to via Wi-Fi or an ethernet cable through a modem is DSL internet. DSL stands for Digital Subscriber Line/Loop and it is a communication medium that receives data via a copper telephone landline. 
    - They operate at a frequency range that doesn't interfere with normal phone calls. 
      - This made it so that you could data transfer and have a phone call at the same time. 
    - Like how dial-up uses modems, DSL technology uses their own modems. 
      - **Digital Subscriber line access multiplexer (DSLAM)** 
        - Just like dial-up modems, these devices establish data connections across phone lines, but unlike dial-up connections, they're usually long running. This means that the connection is generally established when the DSLAM is powered on and isn't torn down until the DSLAM is powered off. 
    - Two common types of DSL:
      - **Asymmetric Digital Subscriber Line (ADSL)**
        -  Features different speeds for outbound and incoming data. Generally, faster download speeds and slower upload. 
          - Home users mostly upload a lot more data compared to their downloads. 
      - **Symmetric Digital Subscriber Line (SDSL)**  
        - Basically the same as ADSL except the upload and download speeds are the same. 
          - Used to be for businesses, but has become common house hold internet as well. 
        - Has an upper cap of 1.544 megabits per second like a T1 line. 
        - Further developments into SDSL have created HDSL.
          - **High bit-rate Digital Subscriber Lines (HDSL)** 
            - These are DSL that provision speeds above 1.544 megabits per second. 

### Cable Broadband  
Originally, all television broadcasts were wireless transmissions sent out by giant television towers and received by smaller antennas in people's homes. 
By using frequencies that don't interfere with television broadcast, cable-based internet access technologies were able to deliver high speed Internet access across these same cables.
  - This is what is referred to as **Cable Broadband.** 
    - Cable is known as a shared bandwidth technology. 
      - Technologies that connect directly to a CO can guarantee a certain amount of bandwidth available over that connection since it's point to point. On the flip side of this, are cable Internet technologies which employ a shared bandwidth model. With this model in place, many users share a certain amount of bandwidth until the transmissions reach the ISPs core network. 
**Cable Modem** 
  - The device that sits at the edge of a consumer's network and connects it to the cable modem termination system, or CMTS. 
    - The CMTS is what connects lots of different cable connections to an ISP's core network. 

### Fiber Connections  
Fiber allows for transmissions to travel much further without degradation of the signal. 
It uses light for data transmission instead of electrical currents. 
**Fiber to the X (FTTX)**
  - Where the X can be one of many things. 
  - **Fiber to the Neighborhood (FTTN)** 
    - The fiber technologies are used to deliver data to a single physical cabinet that serves a certain amount of the population. 
      - From this cabinet, twisted pair copper or coax might be used for the last length of distance. 
  - **Fiber to the Building (FTTB)** 
    - A setup where fiber technologies are used for data delivery to an individual building or basement. After that, twisted pair copper is typically used to actually connect those inside of the building. 
  - **Fiber to the home (FTTH)** 
    - Each individual resident in a neighborhood or apartment building has fiber running to them. 
  - FTTH and FTTB may both also be referred to as **Fiber to the premises (FTTP).**
Instead of a modem, the demarcation point for fiber technologies is known as ONT. 
  -> Demarcation: the physical point at which the public network of a telecommunications company ends and the private network of a customer begins.  
  - **Optical Network Terminator (ONT)** 
    - Converts data from protocols the fiber network can understand, to those that more traditional, twisted-pair copper networks can understand. 
    - Converts the optical signal coming through the fiber into separate signals for TV, voice, and data. The ONT is installed with Fios service on either the outside or inside of your home (garage, basement, closet, etc).  

### Reading for Broadband Protocols 
Broadband communications require a set of instructions, rules, and communication to various network layer protocols to support operation. 
**Point to Point Protocol (PPP)** 
  - A byte-oriented protocol broadly used for high-traffic data transmissions. 
  - PPP functions at the data link layer, which transmits data between two devices on the same network. 
    - It is designed to link devices, so the endpoints do not need to be the same vendor to work. 
  - **Configuring PPP**
    - When configuring PPP for the devices on your network, you have the following options:
      - **Multilink** connection provides a method for spreading traffic across multiple distinct PPP connections. 
      - **Compression** increases throughput by reducing the amount of data in the frame.
    - Authentication occurs when connected devices exchange authentication messages using one of two methods:
      - **Password Authentication Protocol (PAP)** is a password authentication option that is hard to obtain plaintext from if passwords are compromised.
      - **Challenge Handshake Authentication Protocol (CHAP)** is a three-way handshake authentication that periodically confirms the identity of the clients.
    - Error detection includes Frame Check Sequence (FCS) and looped link detection.
      - **Frame Check Sequence (FCS)** is a number included in the frame calculated over the Address, Control, Protocol, Information, and Padding fields used to determine if there has been data loss during transmission.
      - **Looped Link Detection** in PPP detects looped links using magic numbers. A magic number is generated randomly at each end of the connection, so when a looped message is received, the device checks the magic number against its own. If the line is looped, the number will match the sender's magic number, and the frame is discarded.   
  - **Sub-protocols for PPP** 
    - Two sub-protocols for PPP occur on the network layer when the network decides what physical path the information will take. These protocols use the configuration options you set for the endpoints. 
      - **Network Control Protocol (NCP)** will be used to negotiate optional configuration parameters and facilities for the network layer. There is an NCP for each higher layer protocol used by the PPP. 
      - **Link Control Protocol (LCP)** initiates and terminates connections automatically for hosts. It automatically configures the interfaces at each end like magic numbers and selecting for optional authentication. 
Data is sent using PPP in a frame. A frame is a collection of data sent to a receiving point. 

![image](https://github.com/Andyjs789/Bits-and-Bytes/assets/123623728/a4e9af18-57c1-4c45-b4d3-55dd28240dc2)  
PPP uses the following frame format:
  - **Flag** is a single byte and lets the receiver know this is the beginning of the frame. Depending on the encapsulation, there may or may not be a start flag or an end flag.
  - **Address** is a single byte, and it contains the broadcast address.
  - **Control** is a single byte required for various purposes but also allows a connectionless data link.
  - **Protocol** varies from one to three bytes which identify the network protocol of the datagram.
  - **Data** is where the information you need to transmit is stored and has a limit of 1500 bytes per frame.
  - **Frame check sequence (FCS)** is 2 or 4 bytes and is used to verify data is intact upon receipt at the endpoint. 

When the data is packaged in a frame, it undergoes encapsulation.

**Point to Point Protocol over Ethernet (PPPoE)** 
  - Point to Point protocol over Ethernet (PPPoE) is a way of encapsulating PPP frames inside an ethernet frame. PPPoE is a solution for tunneling packets over the DSL connection service provider's IP network and from there to the rest of the Internet. Like PPP, PPPoE provides authentication, encryption, and compression, though it primarily uses Password Authentication Protocol (PAP) for authentication.  
  - PPP is strictly point-to-point, so frames can only go to the intended destination. PPPoE requires a new step because ethernet connections are multi-access enabled (every node connects to another). This requires an additional step called the discovery stage. 
    **The Discovery Stage** establishes a session ID to identify the hardware address. This stage ensures data gets routed to the correct place. 
PPPoE is an encapsulation of PPP inside an ethernet frame. PPPoE retains the same architecture, configuration options, and frame data as PPP but with one extra layer of ethernet encapsulation. 

## WANs  
### Wide Area Network Technologies  
  >EX: You built a company and set up and office with the necessary setups. A non-routable address space for the internal IPs, a DSN and DHSP with a VPN (for people not in the office to connect) accessible by Port Forwarding. But now you have a second office in another city across the country. This is where WAN comes into play.
  -  **Wide Area Network (WAN)** 
    - A WAN acts like a single network, but spans across multiple physical locations. 
    - Usually requires that you contract a link across the internet with your ISP. This ISP handles sending your data from one site to the other, almost like all your computers are in the same physical location.  

Imagine one network of computers on one side of the country and another network of computers on the other. Each of those networks ends at a demarcation point which is where the ISPs Network takes over. The area between each demarcation point and the ISP's actual core network is called a **local loop**. This local loop would be something like a T carrier line or a high speed optical connection to the provider's local regional office. From there, it would connect out to the ISP's core network and the Internet at large. WANs work by using a number of different protocols at the data link layer to transport your data from one site to another.

### Reading for WAN Protocols  
**Physical VS Software-based WANs** 
**WAN router:** Hardware devices that act as intermediate systems to route data amongst the LAN member groups of a WAN (also called WAN endpoints) using a private connection. 
  - WAN routers may also be called border routers or edge routers. 
  - These routers facilitate an organization’s access to a carrier network. WAN routers have a digital modem interface for the WAN, which works at the OSI link layer, and an Ethernet interface for the LAN. 

**Software-Defined WAN (SD-WAN):** Software developed to address the unique needs of cloud-based WAN environments. SD-WANs can be used alone or in conjunction with a traditional WAN. SD-WANs simplify how WANs are implemented, managed, and maintained. An organization’s overall cost to operate a cloud-based SD-WAN is significantly less than the overall cost of equipping and maintaining a traditional WAN. One of the ways that SD-WANs help reduce operational costs is by replacing the need for expensive lines leased from an ISP by linking regional LANs together to build a WAN. 

**WAN optimization** 
  - There are multiple techniques available to optimize network traffic and data storage on a WAN: 
    - **Compression**
      - Reducing file sizes to improve network traffic efficiency. There are many compression algorithms available for text, image, video, etc. The sender and the receiver will need apps that offer the same compression/decompression algorithm to encode and decode the compressed files. 
    - **Deduplication**
      - Prevents files from being stored multiple times within a network to avoid wasting expensive hard drive space. One copy of the file is kept in a central location. All other “copies” are actually file pointers to the single copy of the file. This saves valuable hard drive space, makes performing data backups more efficient, and reduces the amount of time needed to recover from data loss disasters. 
    - **Protocol Optimization**
      - Improves the efficiency of networking protocols for applications that need higher bandwidth and low latency. 
    - **Local Caching**
      - Storing local copies of network and internet files on a user’s computer to reduce the need to resend the same information across the network every time the file is accessed. Some WAN optimization products can cache shared files at one physical LAN location when groups of employees at the location tend to request the same set of files frequently. 
    - **Traffic Shaping**
      - Optimizing network performance by controlling the flow of network traffic. Three techniques are commonly used in traffic shaping: 
        - **Bandwidth Throttling** 
          - Controlling network traffic volume during peak use times
        - **Rate Limiting** 
          - Capping maximum data rates/speeds
     - **Use of Complex Algorithms**
          - Classifying and prioritizing data to give preference to more important traffic (e.g., an organization might want to prioritize private LAN-to-LAN traffic within the organization’s WAN and give a lower priority to employees accessing the public Internet). 

**WAN Protocols** 
  - WAN Internet Protocols are used in conjunction with WAN routers to perform the task of  distinguishing between a private LAN and the related public WAN. Several WAN protocols have been developed over the decades for this task, as well as other purposes, including: 
    - **Packet switching** 
      - A method of data transmission. In packet switching, messages are broken into multiple packets. Each packet contains a header that includes information on how to reassemble the packets, as well as the intended destination of the packets. As a measure to prevent data corruption, the packets are triplicated. 
      - The triplicated packets are sent separately over optimal routes through the internet. 
      - Then, once the packets reach their destination, they are reassembled. 
      - The triplicate copies are compared with one another to detect and correct any data corruption that occurred during transmission (at least two of the three copies should match).  
      - If the data cannot be reassembled and/or data corruption is evident in all three copies, the destination will make a request to the origin to resend the packet. 
    - **Frame relay** 
      - Also a method of data transmission. Frame relay is an older technology originally designed for use on Integrated Services Digital Network (ISDN) lines.  
      - The technology is now used in other network interfaces. Frame relays are used to transmit data between endpoints of a WAN through a packet switching method that works at the OSI data link and physical layers. 
      - A fast data communications network, called a **Frame Relay Network**, is used to transport data packets in frames. The reliability of Frame Relay Networks minimizes the need for error checking. The frames include routing address information for the destination. 
        - **Permanent Virtual Circuits (PVCs)** - Used for long-term data connections. Stays open even when data is not being transmitted. 
        - **Switched Virtual Circuits (SVCs)** - Used in temporary session connections for sporadic communications. 
    - **Asynchronous Transfer Mode (ATM)** 
      - ATM is an older technology that encodes data using asynchronous time-division multiplexing. The encoded data is packaged into small, fixed-sized cells. ATM can send the cells over a long distance, which makes it useful for WAN communications. ATMs uses routers as end-points between ATM networks and other networks. ATM technology has been replaced for the most part by Internet Protocol (IP) technologies. 
    - **High Level Data Control (HLDC)** 
      - An encapsulation or data link protocol that delivers data frames through a network. The frames include multiple fields that can hold information about start and end flags, controls, Frame Check Sequence (FCS), and protocol used. HLDC was developed to use multiple protocols to replace Synchronous Data Link Control (SLDC), which used only one protocol. HDLC includes error correction, flow control, and data transmission through polling. HDLC has three modes to define the relationship between two devices, or nodes, during communications: 
        - **Normal Response Mode (NRM)** - Primary node must give permission to the secondary node to transmit.   
        - **Asynchronous Response Mode (ARM)** - Primary node allows the secondary node to initiate communication. 
        - **Asynchronous Balanced Mode (ABM)** - Both nodes can act as either the primary or secondary nodes. They can each initiate communications without permission. 
    - **Packet over Synchronous Optical Network (SONET) or Synchronous Digital Hierarchy (SDH)** 
      - A communication protocol used for WAN transport. The SONET or SDH communication protocols define how point-to-point links communicate over fiber optics cables. 
    - **Multiprotocol Label Switching (MPLS)** 
      - A technique for optimizing network routing. MPLS replaces inefficient table lookups for long network addresses with short path labels. These labels direct data from node to node.  

### Point-to-Point VPNs aka Site to Site VPN  
These VPN establishes a VPN tunnel between two sites. This operates a lot like the way that a traditional VPN setup lets individual users act as if they're on the network they're connecting to. It's just that the VPN tunneling logic is handled by network devices at either side so that users don't all have to establish their own connections. 
