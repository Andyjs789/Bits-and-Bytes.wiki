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

## Wireless Networking  
### Intro to Wireless Networking Technologies  

  - The most common specifications for how wireless networking devices should communicate are defined by the IEEE 802.11 standards. This set of specifications, also called the 802.11 family make-up the set of technologies we call Wi-Fi. 
    - 802.11 is an evolving family of specifications for wireless local area networks (WLANs) developed by a working group of the Institute of Electrical and Electronics Engineers (IEEE). There are several specifications in the family and new ones are occasionally added. **802.11 = Wi-Fi** 
    - Different 802.11 standards generally use the same basic protocol, but might operate at different frequency bands. 
  - **Frequency Bands** 
    - A certain section of the radio spectrum that's been agreed upon to be used for certain communications. 
      - North America FM radio transmission operates between 88 and 108 megahertz. 
        - This specific frequency band is called the FM broadcast band. 
    - Wi-Fi commonly operate on 2.4 gigahertz and 5 gigahertz bands 
      - There are lots of 802.11 specifications, some common ones are 802.11b, 802.11a,802.11g,802.11n and 802.11ac
        - These are in order that they were adopted. 
  - In terms of our networking model, you should think of 802.11 protocols as defining how we operate at both the phyiscal and the data link layers. 
  - A 802.11 frame has a number of fields. 
    - ![image](https://github.com/Andyjs789/Bits-and-Bytes/assets/123623728/c7d066fe-8706-456b-81a0-53d7ec3a5554)  

    - **Control Field** 
      - This field is 16 bits long and contains a number of sub-fields that are used to describe how the frame itself should be processed, it indicates the amount of data in the message. 
        - This includes what version of the 802.11 was used. 
    - **Duration Field** 
      - It specifies how long the total frame is, the receiver knows how long it should expect to have to listen to the transmissions. 
    - **4 Address fields** 
      - **Wireless access point:** A device that bridges the wireless and wired portions of a network.
        -  A single wireless network might have lots of different access points to cover a large area. Devices on a wireless network will associate with a certain access point. This is usually the one they're physically closest to. But it can also be determined by all sorts of other things like general signal strength and wireless interference. Associations isn't just important for the wireless device to talk to a specific access point. It also allows for incoming transmissions to the wireless device to be sent by the right access point. 
      - There are four because there needs to be room to indicate which wireless access point should be processing the frame. 
        - First we have our normal source address field, which would represent the MAC address of the sending device. 
        - Second we'd have the intended destination on the network.
        - Third we have a receiving address.
          - The receiving address would be the MAC address of the access point that should receive the frame. 
        - Fourth we have a transmitter address.
          - The transmitter address would be the MAC address of whatever has just transmitted the frame. 

        -![image](https://github.com/Andyjs789/Bits-and-Bytes/assets/123623728/1706c4d4-25b5-46af-ad10-c68eb79e5dc6)  
          - The above diagram illustrates the difference between various addresses. 
            - SA(Source Address): Source of the data (MSDU)  --> STA1 
            - TA(Transmitter Address) : STA that transmitted the frame --> STA1, AP1, AP2 
            - RA(Receiver Address) : Immediate recipient of the frame --> AP1, AP2, STA2 
            - DA(Destination Address) : Final recipient of the data (MSDU) --> STA2 
            - BSSID (Basic Service Set IDentifier) : Unique identifier of the BSS, e.g,  the MAC address of the AP in an infrastructure network --> AP1, AP2 
In a lot of situations the destination and receiver address will be the same, just like how the source and transmitter address can be the same. 
    - **Sequence Control Field** 
      - 16 bits long and mainly contains a sequence number used to keep track of the ordering of frames. 
    - **Data Payload** 
      - All of the data of the protocols further up the stack. 
    - **Frame check Sequence** 
      - Contains a checksum used for cyclical redundancy check, just like the ethernet. 

### Wi-Fi6  
Wi-Fi 6, formerly known as 802.11ax, is one of the largest leaps in Wi-Fi technology since its introduction. 

**Benefits of WiFi6** 
The Wi-Fi 6 network protocol is faster and more efficient for networks with a larger number of connected devices.
  - Key benefits of Wi-Fi 6 technology include:
    - **Higher data rates:** Band splitting or increased client group sizes allow for uploading and downloading greater amounts of data.
    - **Increased band capacity:** Band utilization increased from 80mHz to 160mHz, creating a faster connection from the router to connected devices.
    - **Better performance:** The input/output streams are doubled from the 4 by 4 allowed by Wi-Fi 5, to 8 by 8 in Wi-Fi 6, allowing more clients to be grouped. 
    - **Improved power efficiency:** Devices only connect to the network when sending or receiving data, increasing battery life. 

**Capabilities of Wi-Fi 6** 
Wi-Fi 6 technology improves functionality and connectivity.
  - **Channel sharing** for better efficiency and shortens the time it takes to send data once a user gives the send command. 
    - **Target Wake Time (TWT)** improves the network speed and increases battery life by allowing battery-powered devices to sleep when not in use. 
    - **Multi-user MIMO (Multiple Input, Multiple Output)** wireless technology allows more data to be transferred simultaneously. This ability increases capacity and efficiency in high bandwidth applications like voice calls or video streaming.
    - **160 MHz channel utilization** gives more space for transmitting data and increases bandwidth capability.
    - **1024 Quadrature amplitude modulation** combines two signals into a single channel, so more data is encoded.
    - **Orthogonal Frequency Division Multiple Access (OFDMA)** allows for bandwidth splitting, which is assigned dynamically by the access point to separate devices. 
    - **Transmit beamforming** is a technique that sends signals that allow for more efficient higher data rates by targeting each connected device.

**Wi-Fi 6E extends Wi-Fi 6 into 6 GHz**  
Wi-Fi6E is an additional certification for Wi-Fi 6 that has all of the features of Wi-Fi 6 but adds a third 6 GHz band. Wi-Fi 6E has more channels to use to broadcast, including 14 more 80MHz channels and seven more 160MHz channels. The additional channels allow networks with Wi-Fi 6E for better performance even when streaming high-definition video or using virtual reality devices. 

### Alphabet Soup  

**Wi-Fi 2.4 GHz and 5 GHz frequencies**  
  - There are multiple wireless technologies available today that use various frequencies ranging from radio to microwave bands. 
    - These wireless technologies include Wi-Fi, Z-Wave, ZigBee, Thread, Bluetooth, and Near Field Communication (NFC). 
  - Radio and microwave frequency bands each have specific ranges that are divided into channels. Wi-Fi uses the 2.4 GHz and 5 GHz microwave radio frequency band ranges for sending and receiving data. Some Wi-Fi routers use multiple channels within each range to avoid signal interference and to load-balance network traffic.
  - The following is a comparison of the performance characteristics between both frequency bands:
    - **2.4 GHz** 
      - **Advantages:** 
        - Has the longest signal range from 150 feet (45 meters) indoors to 300 feet (92 meters) outdoors. 
        - Can pass through walls and other solid objects. 
      - **Disadvantages:** 
        - The long signal range also increases the chances of Wi-Fi traffic being intercepted by cybercriminals. 
        - Includes a limited number of channels. Can range from 11 to 14 channels, depending on regulations in the country of use. 
        - Can experience network traffic congestion and interference with other Wi-Fi networks and wireless technologies, such as BlueTooth, that overlap the 2.4 GHz frequency bands. 
        - Microwave ovens also work in the 2.4 GHz frequency band and can cause Wi-Fi interference. 
        - Under specific conditions, the maximum achievable data rate is 600 Mbps. 
    - **5 GHz** 
      - **Advantages** 
        - Includes significantly more channels than 2.44 GHz. 
        - Experiences fewer interference problems and less wireless network traffic congestion than 2.4 GHz. 
        - Can achieve over 2 Gbps data transfer speeds under specific conditions. 
      - **Disadvantages** 
        - The wireless range is limited to 50ft indoors and 100ft outdoors. 
        - Does not penetrate walls and other solid objects as well as 2.4 GHz. 

**IEEE 802.11 standards**  
  - In 1997, the Institute of Electrical and Electronics Engineers (IEEE) ratified the first 802.11 standard for wireless fidelity (later branded as Wi-Fi). The standard was first published for use by computer device manufacturers to use as a common protocol for wireless communications. 
  - The IEEE has amended the 802.11 specifications multiple times over the years with updates and additional enhancements to 802.11 Wi-Fi. The IEEE names each new amendment with one or two letters appended to 802.11 (e.g., 802.11n or  802.11ax). The IEEE plans to continue updating the 802.11 specifications until a new technology replaces Wi-Fi. 
  - The majority of wireless networks use the IEEE 802.11 standards for Wi-Fi. Wi-Fi networks include client devices (e.g., laptops, tablets, smartphones, IoT devices, etc.) that are configured to connect to wireless access points. 
    - This configuration is referred to as **Infrastructure mode.** 
  - Access points can serve both wireless and wired network traffic. For wired traffic, the access point works as a bridge between wireless devices and a wired network. The access point connects to an Ethernet switch through a wired Ethernet cable.  

The various amended 802.11 specifications use the same fundamental data link protocol. However, some characteristics may vary at the OSI physical layer, including: 
  - Signal ranges 
  - Modulation techniques 
  - Transmission bit rates 
  - Frequency bands 
  - Channels 

This picture will show the updates of 802.11 over the years. 
![image](https://github.com/Andyjs789/Bits-and-Bytes/assets/123623728/df383c08-3c9e-4143-8f81-fb6c70479485)  

**IEEE 802.11 major updates list:**  
  - **802.11a (1999) - Wi-Fi 2** 
    - Designed for 5 GHz frequency band only 
    - Offered a maximum data rate of 54 Mbps 
    - Offered a maximum signal range of 400 feet (120 m) 
    - Defined 23 non-overlapping channels at 20 MHz wide 
  - **802.11b (1999) - Wi-Fi 1**
    - Designed for 2.4 GHz frequency band only 
    - Offered a maximum data rate of 11 Mbps 
    - Offered a maximum signal range of 450 feet (140 m) 
    - Defined 14 overlapping channels (frequent cause of interference) 
  - **802.11g (2003) update to 802.11b - Wi-Fi 3**
    - Improved 2.4 GHz frequency band only 
    - Increased the maximum data rate to 54 Mbps 
  - **802.11n (2009) bandwidth increase - Wi-Fi 4**
    - Improved both 2.4 GHz and 5 GHz frequency bands
    - Access points could offer “dual-band” support with each band implemented by a separate radio. 
    - Increased bandwidth and reliability with “multiple input multiple output" (MIMO) technology. 
    - Allowed “channel bonding” for 5 GHz (two adjacent channels could be combined). 
    - Increased the maximum data rate to 72 Mbps per stream and 150 Mbps per stream for bonded channels. With specific configurations, the maximum data rate could be as high as 600 Mbps. 
    - Increased maximum signal range of 825 feet (250 m) 
  - **802.11ac (2014) and Wave 2 (2015) bandwidth increases - Wi-Fi 5**
    - Improved the 5 GHz frequency band only, though access points could still offer dual band support for older 2.4 GHz specifications.
    - Access points could offer triband support (one 2.4 GHz and two 5 GHz radios). 
    - Supported wider bonded channels at 80 and 160 MHz. 
    - Allowed up to eight streams with each 80 MHz channel. 
    - Increased maximum data rates to 1 Gbps and could be as high as 2.2 Gbps for specific configurations. Wave 2 increased the maximum data rate to 6.9 Gbps. 
    - Increased sent data transmissions to up to 4 clients at the same time. This was achieved by allowing access points to use multiple antennas through downlink multiuser MIMO (DL MU-MIMO) technology. 
  - **802.11ax (2019) bandwidth increases - Wi-Fi 6**
    - Improved data stream rates to 600 Mbps per 80 MHz channel, with combined data rates of over 1 Gbps for the 2.4 GHz frequency and 4.8 Gbps for the 5 GHz frequency. 
    - Increased sent data transmissions to up to 8 clients at the same time with downlink MU-MIMO. 
    - Added support for full-duplex MU-MIMO to receive uplink data from multiple client devices. 
    - Added support for “orthogonal frequency division multiple access” (OFDMA), which works with MU-MIMO to sustain high data rates during periods of high client device traffic. 
    - Requires all client devices to use WPA3 security protocols. 
  - **Wi-Fi 6e (2020) bandwidth increases**
    - Added support for a new 6 GHz frequency band, which has a combined maximum data rate speed of 10 Gbps (shared by multiple devices). 
    - Added new channels to reduce interference. 
    - Improved frequency space for 80 and 160 MHz channels. 

### Internet of Things (IOT) Transfer Protocols  
The Internet of Things (IoT) describes the network of physical objects—“things”—that are embedded with sensors, software, and other technologies for the purpose of connecting and exchanging data with other devices and systems over the internet. 

**Data Protocol models used with IoT** 
There are two common data protocol models to illustrate how low-power IoT devices share data: 
  - **Request/Response model:** Often used in distributed systems where the communication flow between servers and clients consists of requests and responses for data. Examples include HTTP and CoAP (described in the “IoT data protocols at the application layer” section below) 
  - **Publish/Subscribe model:** A framework for message exchanges between publishers (hosts) and subscribers (clients) that are routed through a broker. Subscribers can sign up to a channel to receive notices through the broker when the publisher releases new messages. Examples: MQTT and AMQP (described in the “IoT data protocols at the application layer” section below).

### IoT Data Protocols at the Application Layer  
IoT devices can collect environmental data around their physical location (e.g., temperature),  equipment data (e.g., maintenance status), and metered data (e.g., electricity usage). Data protocols are needed to transfer and format the data for use by applications that interface with either humans or automated systems. IoT devices can be configured to use various data transfer and formatting protocols at the OSI application/software layer of communication. 

  - Most IoT devices can use at least one of the following data transfer protocols:

    - **HyperText Transfer Protocol / Secure (HTTP/HTTPS):** HTTP and HTTPS are the most widely used information transfer protocols across the World Wide Web (WWW). The protocols define how information is formatted and transmitted. HTTP/HTTPS uses ASCII formatting, has a header size of 8 bytes, and is designed for transmitting documents. HTTP/HTTPS use either Transmission Control Protocol (TCP) or User Datagram Protocol (UDP) for sending information across the internet. HTTP/HTTPS uses the request/response model. When a website address is entered into a browser, HTTP/HTTPS sends a request to the site’s web server, which then returns an HTTP/HTTPS formatted response to the browser. The protocols use ports 80 or 8080 and data security is provided on the HTTPS version of the protocol. HTTP is supported by Google Cloud IoT Core for device-to-cloud communication. 
    - **Machine-to-Machine (M2M) Communication Protocols:** A set of direct communication methods for low-power devices, machines, and systems. There are three primary architectural and protocol groups in M2M electronic communications: 
      - **Representational State Transfer (REST):** An architectural style for communication amongst web accessible systems. 
      - **Service-oriented Architectures (SOA):** An architecture for data exchanges in industrial automation systems.  
      - **Message Oriented Protocols:** A protocol for asynchronous data transfers for distributed systems. 

    - **Message Queue Telemetry Transport (MQTT):** An IoT data-centric interaction protocol for M2M that uses a simple publish-subscribe model. MQTT supports Quality of Service (QoS), uses TCP for sending information, and utilizes Secure Sockets Layer (SSL) and Transport Layer Security (TLS) for security. MQTT using binary format and 2-byte header sizes for efficient messaging. MQTT is supported by Google Cloud IoT Core for device to cloud communication. 
    - **Constrained Application Protocol (CoAP):** A web transfer protocol for IoT constrained nodes and networks designed for M2M applications. CoAP is used for IoT applications like building automation and smart energy management. CoAP is very similar to HTTP: both are based on the REST model and both place resources on a server that is accessible to clients via a URL. 
    - **Advanced Message Queuing Protocol (AMQP):** An open standard for messaging amongst applications in different organizations and/or platforms. Its purpose is to remove vendor lock-in for app communication. In addition to interoperability, AMQP also offers reliability and security. 
    - **Extensible Messaging and Presence Protocol (XMPP):** A decentralized, open standard for chat, messaging, video and voice calls, collaboration tools, and more. Built upon Jabber, XMPP offers a proven communication technology that is extensible, flexible, and diverse. 
    - **Data Distribution Service (DDS):** An API standard and middleware protocol from the Object Management Group. Middleware exists in the OSI applications layer, between software and the operating system. DDS uses the publish-subscribe communications model. DDS is also data-centric, provides low-latency data connectivity, and helps the devices in an IoT ecosystem share data more efficiently. DDS is reliable, scalable, and provides control of QoS parameters, including bandwidth and resource limits. 

## Wireless Network Configurations  
  - **Ad-hoc Networks** 
    - A wireless network that allows easy connection establishment between wireless client devices in the same physical area without the use of an infrastructure device, such as an access point or a base station. 
    - Every device involved with the network communicates with every other device within range. 
      - People will use it to share/exchange photos, videos, and contact. 
      - Can be used in industrial or warehouse settings where the pieces of equipment might need to communicate with each other but nothing else. 
      - 
  - **Wireless LANS or WLANS** 
    - One or more access points act as a bridge between wireless and wired network. 
      - WLANS can connect any device using wireless communication 
  - **Mesh Network** 
    - A group of connectivity devices, such as Wi-Fi routers that act as a single network, so there are multiple sources of connectivity around your house instead of just a single router. Google calls the first mesh device you set up a router, and each additional mesh device a point.  

## Wireless Channels  
  - **Channels** 
    - Individual, smaller sections of the overall frequency band used by a wireless network. 
    - A specific division of frequencies in a specific wireless band. 
    - They help address Collision Domain
      - Anyone network segment where one computer can interrupt another.  
      - So when two or more transmissions occur at the same time, also called a collision, all devices in question have to stop their transmissions. They wait a random amount of time and try again when things quiet down. This really slows things down.  
        - Collisions have been mostly reduced on wired networks through **Switches.** 
          - A network switch forwards data packets between devices. Switches send packets directly to devices, rather than sending them to networks like a router does. 
  - When we discussed the frequency bands we used by Wi-Fi, we just mentioned 2.4 gigahertz and five gigahertz. This is because that's really just shorthand for where these frequency bands actually begin for wireless networks that operate on the 2.4 gigahertz band. What we really mean is that they operate on roughly the band from 2.4 gigahertz to 2.5 gigahertz between these two frequencies are a number of channels, each with a width of a certain megahertz. Since different countries and regions have different regulatory committees for what radio frequencies might be used for what. Exactly how many channels are available for use depends on where in the world you are. 
  - Some channels overlap, but some are far enough apart so they won't interfere with each other at all. Let's look again at an 802.11 B network running on the 2.4 gigahertz band because it's really the simplest and the concepts translate to all other 802.11 specifications. 
    - ![image](https://github.com/Andyjs789/Bits-and-Bytes/assets/123623728/405bbe4a-ef5d-4f1c-a71b-f1a47dd4cf79)  
      - As you can see in the image, with a channel width of 22 megahertz, Channel 1 with its midpoint at 2.412 megahertz is always completely isolated from channel 6with its midpoint at 2.437 megahertz. For an 802.11 B network this means that channels 1 and 6 and 11 are the only ones that never overlap at all. 

### Wireless Security  
  - **Wired Equivalent Privacy (WEP)** 
    - An encryption technology that provides very low level of privacy. 
    - It's important to know that the number of bits in an encryption key corresponds to how secure it is. The more bits in a key the longer it takes for someone to crack the encryption. 
    - WEP only uses 40 bits and could be cracked in just a few minute. 
  - **Wi-Fi Protected Access (WPA)** 
    - Uses 128-bit key by default. 
  - **WPA 2 (Most common)** 
    - Uses a 256-bit key by default. 
  - **MAC Filtering** 
    - You configure your access points to only allow for connections from a specific set of MAC addresses belonging to devices you trust. 
    - This doesn't do anything more to help encrypt wireless traffic being sent through the air, but it does provide an additional barrier preventing unauthorized devices from connecting to the wireless network itself. 

### Protocols and Encryption  

  - WPA3 will be replacing WPA2 and here are the advantages: 
    - Simplified wireless security 
    - Stronger authentication  
    - Powerful encryption  
    - Stable business continuity 
    - Enhanced security methods 
    - Replacement for legacy protocols 
    - Protected Management Frames (PMF) requirement for enterprise networks 
WPA3 offers two versions, a personal and an enterprise version.

**WPA3-Personal**  
WPA3-Personal is intended for individual users and personal/home Wi-Fi networks. This protocol addresses common cybersecurity weaknesses that affect consumers’ wireless devices. It also simplifies Wi-Fi security for users. The improvements to WPA3-Personal include:
  - **Natural password selection**  
    - Gives users the ability to set passwords that are easier for the user to remember. 
  - **Increased ease of use:** 
    - Users do not need to change the way they connect to Wi-Fi to benefit from WPA3’s improved security. 
  - **Forward secrecy:** 
    - If a password is stolen, WPA3 can continue to protect data that is transmitted. 
  - **Simultaneous Authentication of Equals (SAE):** 
    - WPA3-Personal improves upon the WPA2-Personal Pre-Shared Key (PSK) handshake protocol. SAE uses PSK to generate a Pairwise Master Key (PMK). The PMK uses password-based authentication and is shared between a Wi-Fi access point and a wireless device. The pair use a complex, multi-stage process for proving to one another that they each possess the PMK. This complex handshake makes it extremely difficult for cybercriminals to intercept packets in order to extract an identifiable authentication key. If the SAE transaction is successful, the wireless device will pass the authentication stage and gain access to the secured Wi-Fi network. 

The SAE authentication also reduces the probability of successful dictionary and brute force attacks, in which cybercriminals try to crack short, weak, and commonly used passwords. Additionally, SAE corrects a weakness exploited by cybercriminals who could perform key reinstallation attacks (KRACKs) when in close proximity to a Wi-Fi user. This type of attack could decrypt data and expose passwords, credit card information, photos, chats, emails, and more.  

**WPA3-Enterprise**  
WPA3-Enterprise is intended for business networks with multiple users. This protocol addresses the WPA2-Enterprise weaknesses that cybercriminals have been able to exploit. In addition to the WPA3-Personal SAE improvements, the WPA3-Enterprise security improvements and options include: 
  - **Galois/Counter Mode Protocol (GCMP-256):** 
    - The Advanced Encryption Standard (AES) with GCMP-256-bit encryption replaces the WPA2 128-bit AES-Counter Mode Protocol (CCMP) Cipher Block Chaining Message Authentication Code (CBC-MAC). GCMP  for data integrity. The GCMP-256-bit encryption strength takes significantly more computing power for cybercriminals to crack than 128-bit encryption. The average person would not have access to that level of computing power. GCMP-256-bit encryption provides a stronger security protocol and makes it harder for cybercriminals to perform Meddler-in-the-Middle attacks. 
  - **Opportunistic Wireless Encryption (OWE):** 
    - OWE improves upon the WPA2 wireless encryption standard of 802.1x Open Authentication and Extensible Authentication Protocol (EAP). In WPA2, EAP required additional support to help it encrypt and authenticate login credentials. In the WPA3 protocol, OWE replaces EAP with a solution that encrypts and authenticates all wireless traffic. It also replaces Wi-Fi passwords by assigning a unique key to each device that has permission to access the network. This technology repairs a weakness Wi-Fi users experience in open networks, which are often found in restaurants, coffee shops, hotels, airports, malls, and more. 
  - **Wi-Fi Device Provisioning Protocol (DPP):** 
    - DPP improves upon the WPA2 Wi-Fi Protected Setup (WPS) encryption technology between wireless devices and routers. WPA3’s DPP uses QR codes or NFC tags to grant passwordless Wi-Fi access to wireless devices.
  - **384-bit Hashed Message Authentication Mode (HMAC) with Secure Hash Algorithm (SHA):** 
    - HMAC creates hash code from a secret key. This hash code is sent with each message passed between a Wi-Fi access point and a user’s device. The hash code from the origin of the message is compared to the hash code from the receiver of the message to determine if the hash codes match. A discrepancy between the two hashes would indicate that the message was compromised or corrupted during transmission.   
  - **Elliptic Curve Diffie-Hellman Exchange (ECDHE) and Elliptic Curve Digital Signature Algorithm (ECDSA):** 
    - In WPA3, key management and authentication use the ECDHE protocol and ECDSA encryption for faster performance. The protocol is supported by most browsers. This key management technology replaces the WPA2 4-way handshake. 

## Cellular Networking (Mobile Networking)  
Just like Wi-Fi, cellular networking operates over radio waves and there are specific frequency bands specifically reserved for cellular transmissions. One of the biggest differences is that these frequencies can travel over longer distances more easily, usually over many kilometers or miles. Cellular networks are built around the concept of cells. Each cell is assigned a specific frequency band for use. Neighboring cells are set up to use bands that don't overlap. 
  - Cell towers can be thought like access points, just with a much larger range. 

## Mobile Device Networks  

Keep in mind that wireless networking works by sending a radio signal between two antennas. What? You don't see an antenna? Well surprise your device has one, it might be printed on a circuit board or it might have a wire or ribbon that runs through your device. The radio signal will get weaker the farther it has to travel, especially if it passes through or reflects off of things between the two antennas. Mobile devices can go with you to places where there's too much distance or interference for the wireless signal to be reliable. 

## Wireless Network Protocols for IoT  

IoT devices can use both wired and wireless methods to connect to the Internet. For wireless connections, there are multiple network protocols that manufacturers configure IoT devices to use. Some of these network protocols support global internet connectivity, while others are intended for short-distance Personal Area Networks (PANs). Network protocols connect at the OSI physical layer. 

Most IoT devices can use at least one of the following network protocols: 

  - **Wireless-Fidelity (Wi-Fi):** 
    - Wi-Fi is the more familiar brand name for the IEEE 802.11 standard for wireless networks. Wi-Fi is the most common wireless protocol across the world, with billions of devices capable of using Wi-Fi, including many IoT devices. Wi-Fi is a great option when needing to integrate IoT devices into an existing IP network that is connected to the internet. Wi-Fi 6 can support up to 500 Mbps data transfer speeds, for fast performance with large amounts of data. IoT networks often include a hub or a control system that uses Wi-Fi to facilitate wireless networking. 
    - As you have learned previously, Wi-Fi networks communicate on radio frequencies 2.4 GHz and 5 GHz. The 2.4 GHz frequency extends to 150 feet (45 meters) indoors and 300 feet (92 meters) outdoors. However, the 2.4 GHz frequency can experience congestion due to a limited number of channels. Plus, 2.4 GHz is more likely to experience interference from other nearby devices that use the same frequency, like microwaves. The 5 GHz frequency provides a stronger signal than 2.4 GHz and has more channels to handle more traffic. The 5 GHz drawback is that its range is limited to 50 feet (12 meters) indoors and 100 feet (30.6 meters) outdoors. 
  - **IEEE 802.15.4:** 
    - An inexpensive, low-power wireless access technology intended for IoT devices that operate on battery power. IEEE 802.15.4 uses the 2.4 GHz or lower radio band frequencies. IEEE 802.15.4 is normally used for low-rate wireless personal area networks (LR-WPANs) and uses a 128-bit encryption. Examples of IoT technologies that use IEEE 802.15.4 network connections include:
      - **ZigBee:** 
        - An LR-WPAN intended for smart home use. However, ZigBee has also been adopted globally for commercial IoT products. ZigBee includes a universal language that facilitates the interoperability of smart objects through a self-healing mesh network. ZigBee LR-WPAN networks can be accessed through Wi-Fi or Bluetooth. 
  - **Thread:** 
    - A low-latency wireless mesh networking protocol based on IPv6 addressing and existing open standards and technologies. These characteristics make thread networks compatible with a broad spectrum of IoT ecosystems. Thread devices do not use proprietary gateways or translators, making them inexpensive and easier to implement and maintain than other wireless technologies. Thread is used by the Google Nest Hub Max.
  - **Z-Wave:** 
    - An interoperable, wireless mesh protocol (described below) that is based on low powered radio frequency (RF) communications. The Z-Wave protocol uses an RF signal on the 908.2MHz frequency band and extends 330 feet. Z-Wave allows users to control and monitor IoT smart devices. Z-Wave is inexpensive, reliable, and simple to use. The Z-wave protocol supports a closed network for security purposes. Over 3300 types and models of home and business IoT devices are certified to use Z-Wave technology, with more than 100 million devices in use worldwide.   
  - **Wireless mesh network (WMN):** 
    - Mesh networks are used by many popular wireless IoT network protocols, like Zigbee and Z-Wave, for device communication. Wireless mesh networks use less power than other wireless connectivity options. Wireless mesh is a decentralized network of connected wireless access points (WAP), also called nodes. Each WAP node forwards data to the next node in the network until the data reaches its destination. This network design is “self-healing,” meaning the network can recover on its own when a node fails. The other nodes will reroute data to exclude the failed node. Wireless mesh is a good option for high reliability and low power consumption, which is better for battery powered IoT devices. Wireless mesh networks can be configured to be full or partial mesh:
      - **Full mesh network:** Every node can communicate with all of the other nodes in the network. 
      - **Partial mesh network:** Nodes can only communicate with nearby nodes.
  - **Bluetooth:** 
    - Bluetooth is a widely used wireless network that operates at a 2.45 GHz frequency band and facilitates up to 3 Mbps connections among computing and IoT devices. Bluetooth has a range of up to 100 feet (30.6 meters) and can accommodate multiple paired connections. It is a good choice for creating a short distance wireless connection between Bluetooth enabled devices. Bluetooth is often used by computing devices to manage, configure, control, and/or collect small amounts of data from one or more close range IoT devices. For example, Bluetooth may be used to control smart home lighting or thermostat IoT devices from a smartphone. 
  - **Near-Field Communication (NFC):** 
    - NFC is a short-range, low data, wireless communication protocol that operates on the 13.56 MHz radio frequency. NFC technology requires a physical chip (or tag) to be embedded in the IoT device. NFC chips can be found in credit and debit cards, ID badges, passports, wallet apps on smartphones (like Google Pay), and more. A contactless NFC scanner, like a Point-of-Sale (PoS) device, is used to read the chip. This scanner communication connection often requires the IoT device to be within 2 inches (6 cm) of the scanner, but some NFC chips have an 8 inch (20 cm) range. This short-distance range helps to limit wireless network security threats. However, criminals can carry a portable NFC scanner into a crowded area to pick up NFC chip data from items like credit cards stored inside purses and wallets. To protect against this type of data theft, the cards should be placed inside special NFC/RFID sleeves that make the chips unreadable until they are removed from the sleeves. NFC technology may also be used in the pairing process for Bluetooth connections. 
  - **Long Range Wide Area Network (LoRaWan):** 
    - LoRaWan is an open source networking protocol designed to connect battery powered, wireless IoT devices to the Internet for widely dispersed networks.

## Module 5 Glossary  
  - **Ad-Hoc network:** 
    - A network configuration without supporting network infrastructure. Every device involved with the ad-hoc network communicates with every other device within range, and all nodes help pass along messages
  - **Asymmetric Digital Subscriber Line (ADSL):** 
    - A device that establishes data connections across phone lines and different speeds for uploading and downloading data
  - **Baud rate:** 
    - A measurement of how many bits could be passed across a phone line in a second
  - **Bluetooth:** 
    - The most common short range wireless network
  - **Broadband:** 
    - Any connectivity technology that isn't dial-up Internet
  - **Cable modem:** 
    - A device that sits at the edge of a consumer's network and
connects it to the cable modem termination system
  - **Cable modem termination system:** 
    - Connects lots of different cable connections
to an ISP's core network
  - **Channels:** 
    - Individual, smaller sections of the overall frequency band used by a wireless network
  - **Collision domain:** 
    - A network segment where only one device can communicate at a time
  - **Data payload section:** 
    - Has all of the data of the protocols further up the stack of a frame
  - **Dial-up:** 
    - Uses POTS for data transfer, and gets its name because the connection is established by actually dialing a phone number
  - **DSL:** 
    - Digital subscriber line was able to send much more data across the wire than traditional dial-up technologies by operating at a frequency range that didn't interfere with normal phone calls
  - **DSLAM:** 
    - Digital Subscriber Line Access Multiplexers are devices that connect multiple DSL connections to a high-speed digital communications channel
  - **Duration field:** 
    - Specifies how long the total frame is
  - **Frame check sequence:** 
    - It is a 4-byte or 32-bit number that represents a checksum value for the entire frame
  - **Frame control field:** 
    - 16 bits long, it contains a number of sub-fields that are used to
describe how the frame itself should be processed
  - **Frequency band:** 
    - A certain section of the radio spectrum that's been agreed upon to be used for certain communications
  - **FTTB:** 
    - Fiber to the building, fiber to the business or even fiber to the basement, since this is generally where cables to buildings physically enter. FTTB is a setup where fiber technologies are used for data delivery to an individual building
  - **FTTH:** 
    - Fiber to the home. This is used in instances where fiber is actually run to each individual residents in a neighborhood or apartment building
  - **FTTN:** 
    - Fiber to the neighborhood. This means that fiber technologies are used to deliver data to a single physical cabinet that serves a certain amount of the population
  - **FTTP:** 
    - Fiber to the premises. FTTH and FTTB may both also be referred to as FTTP
  - **FTTX:** 
    - Stands for fiber to the X, where the X can be one of many things
  - **HDSL:** 
    - High Bit-rate Digital Subscriber Lines. These are DSL technologies that provision speeds above 1.544 megabits per second
  - **MAC filtering:** 
    - Access points are configured to only allow for connections from a specific set of MAC addresses belonging to devices you trust
  - **Mesh networks:** 
    - Like ad-hoc networks, lots of devices communicate with each other device, forming a mesh if you were to draw lines for all the links between all the nodes
  - **Metered connection:** 
    - An internet connection where all data transfer usage is tracked. Cell phone plans that have a limit on data usage per month or that charge based on usage are examples of metered connections
  - **Non-metered connection:** 
    - A connection where your data usage is not tracked or limited, instead you are charged a flat fee for unlimited and unrestricted usage. A Wi-Fi connection is an example of a non-metered connection 
  - **Optical Network Terminator:** 
    - Converts data from protocols the fiber network can
understand to those that are more traditional twisted pair copper networks can understand
  - **Pairing:** 
    - When a wireless peripheral connects to a mobile device, and the two devices exchange information, sometimes including a PIN or password, so that they can remember each other
  - **Point-To-Point VPN:** 
    - Establishes a VPN tunnel between two sites but VPN tunneling logic is handled by network devices at either side, so that users don't all have to establish their own connections
  - **Receiving address:** 
    - The MAC address of the access point that should receive the frame
  - **Symmetric Digital Subscriber Line (SDSL):** 
    - A device that establishes data connections across phone lines and has upload and download speeds that are the same
  - **Sequence control field:** 
    - A field that is 16 bits long and mainly contains a sequence number used to keep track of ordering the frames
  - **Short-range wireless network:** 
    - It is what mobile devices uses to connect to their peripherals
  - **T-Carrier technologies:** 
    - Technologies Invented to transmit multiple phone calls over a single link. Eventually, they also became common transmission systems to transfer data much faster than any dial-up connection could handle
  - **Transmitter address:** 
    - The MAC address of whatever has just transmitted the frame
  - **Wi-Fi Protected Access (WPA):** 
    - A security program that uses a 128-bit key to protect wireless computer networks, which makes it more difficult to crack than WEP
  - **Wide area network:** 
    - Acts like a single network but spans across multiple physical locations. WAN technologies usually require that you contract a link across the Internet with your ISP
  - **Wired Equivalence Privacy (WEP):** 
    - An encryption technology that provides a very low level of privacy. WEP should really only be seen as being as safe as sending unencrypted data over a wired connection
  - **Wireless access point:** 
    - A device that bridges the wireless and wired portions of a network
  - **Wireless LANS (WLANS):** 
    - One or more access points act as a bridge between a wireless and a wired network
  - **Wireless networking:** 
    - Networks you connect to through radios and antennas