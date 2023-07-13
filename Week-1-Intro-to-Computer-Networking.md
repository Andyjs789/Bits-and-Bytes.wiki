# TCIP/IP Five-Layer Network Model  
1. **Physical**  
  - Represents the physical devices that interconnect computers.  
    - Networking cables and the connectors that join devices together.  
    - Specifications describing how signals are sent over connections.   
2. **Data Link** AKA: Network Interface or Network Access Layer  
  - Responsible for defining a common way of interpreting the signals so network devices can communicate.  
    - Most common protocol is ethernet.  
      - The Ethernet standards also define a protocol responsible for getting data to nodes on the same network or link.  
3. **Network Layer** AKA: Internet Layer   
  - Allows different networks to communicate with each other through devices known as routers.  
  - Responsible for getting data delivered across a collection of networks.  
    - Internetwork is a collection of networks connected together through routers.  
    - >EX: Internet  
    - Most common protocol used is IP (Internet Protocol)  
  - Network software is divided into client and server categories.  
    - Client  
      - Initiates a request for data   
    - Server  
      - Answers the request across the network  
4. **Transport Layer**  
  - While the network layer delivers data between two individual nodes; the transport layer sorts out which client and server programs are suppose to get that data.  
    - Even though you have your email and a web browser up, the transport layer makes sure that your emails end up in your email application and web pages end up in your web browser.  
  - Most common protocol is TCP.  
    - TCPIP is a completely different protocol serving different purposes. 
  - Other protocols also use IP known as *User Data Gram Protocol* or UDP. 
    - The biggest difference between the two is that TCP provides mechanisms to ensure that data is reliably delivered while UDP does not.  
5. **Application Layer**  
  - The content of said application you're trying to access.  
>EX of ALL LAYERS: The physical layer is the delivery truck and the roads. The data link layer is how the delivery trucks get from one intersection to the next over and over. The network layer identifies which roads need to be taken to get from address A to address B. The transport layer ensures that delivery driver knows how to knock on your door to tell you your package has arrived. And the application layer is the contents of the package itself.  

>**NOTE**: The most well known other model is OSI model. The primary difference is that the OSI has 7 layers due to them breaking the application layer into 3 layers.  

# **The Basics of Networking Devices**  

## Cables 
 - Cables allow data to be transmitted   
    - Two different kinds:   
      - **Copper**  
        - They're made up of multiple parts of copper wires inside plastic insulator
        - Computers send information through binary of 1's and 0's. 
          - The sending device communicates binary data through copper wires by changing the voltage between two ranges.  
        - The most common forms of copper twisted pair cables in networking are: *Cat5, Cat5e, and Cat6* (AKA: Category 5 or Category 6 cables)  
          - These categories have different physical characteristics like the number of twists in the pair of copper wires that result in different usable lengths and transfer rates.  
            - Cat5 is the oldest model and has been replaced by Cat5e and Cat6.  
              - Cat5's are replaced because their internals have increase in *Crosstalk* 
                - **Crosstalk**  
                  - An electrical pulse on one wire is accidentally detected on another wire creating a network error.  
      - **Fiber**  (AKA: Fiber Optic)  
        - Contain individual optical fibers, which are tiny tubes made out of glass about the width of a human hair.  
        - Uses tubes that transport beams of light that carry the binary data. 
        - Used a lot in areas where there are a lot of electromagnetic interference. 
        - Much faster and can transport over longer distances than copper without suffering the potential data loss.  

## Hubs and Switches  
  - **Hub**  
    - A physical layer device that serves as a central location through which data travels through.  
      - All devices connected to a hub will end up talking to all other devices at the same time.  
        - This causes a lot of noise on the network and creates a **Collision Domain**  
          - **Collision Domain**  
            - A network segment where only one device can communicate at a time.  
              - If multiple systems try to send data at the same time, the electrical pulses sent across the cable can interfere with each other. This causes these systems to have to wait for a period before they try sending the data again. Because of this reason, hubs are *rarely* used now.  
  - **Network Switch**  
    - Hubs are part of Layer 1 and Network Switches are part of Layer 2. 
      - This means that a switch can inspect the contents of the ethernet protocol data being sent around the network and determine which system that data is suppose to go to.  

## Routers  
  > NOTE: Hubs and Switches are used to connect computers on a single network or LAN network.  
  - **Router**  
    - A device that knows how to forward data between independent networks.  
    - A router operates at the network layer, Layer 3.  
      -  Switches inspect ETHERNET data to determine where to send things while a router can inspect IP data to determine where to send things.  
      - Once a router (Home or office) forwards the traffic to the ISP; a more sophisticated type of router takes over.  
    - **Core Router**  
     - They have many different connections to many other routers. The deal with much more complex decisions in where the data is suppose to go. 
    - **Border Gateway Protocol** (BGP)  
      - Routers share data with each other via this protocol, which lets them learn about the most optimal paths to forward traffic.  

## Servers and Clients  
  - **Node**  
    - A device connected to a network  
  - Server  
    - Something that provides data to something requesting that data.  
  - Client  
    - Receiving the data  
>OVERALL: A server is anything that can provide data to a client, but we also use the words to refer to the primary purpose of various nodes on our network.  

# The Physical Layer  
The physical layer consists of devices and means of transmitting bits across computer networks.  
- **Bit**
  - The smallest representation of data that a computer can understand. One or Zero.  
    - All forms of the physical layers are sending ones and zeros across many different networks. 
      - A standard copper network cable, once connected to devices on both ends, will carry a constant electrical charge. The ones and zeros are sent through the network cables and the process is called modulation. 
        - **Modulation**  
          - A way of varying the voltage of this charge moving across the cables.  
            - When used for computer networks, this modulation is known as line coding.  
              - **Line Coding**  
                - Allows the devices on either end of a link to understand that the charge is a Zero or One.  

## Twisted Pair Cabling and Duplexing  
- **Twisted Pair Cable**
  - The most common type of cabling used for connecting computing devices.  
    - It features pairs of copper wires that are twisted together. 
      - It's twisted so it can protect against electromagnetic interference and cross-talk from other pairs. 
        - **Cat Six** 
          - Has eight wires consisting of four twisted pairs inside a single jacket.  
  - These cables allow for duplex communication. 
- **Duplex Communication**  
  - The concept that information can flow in both directions across the cable.  
    - It uses one or two pairs for communication in one direction and then the other or one or two pairs for communicating in the other direction.  
- **Full Duplex**  
  - Devices on either side of a networking link can both communicate with each other at the exact same time.  
- **Half Duplex**  
  - Even though communication is possible in each direction, only one device can be communicating at a time.  
- **Simplex Communication**  
  - A one-way communication system where information is transmitted from one device to another, but the receiving device cannot send information back to the transmitting device. In other words, simplex communication is a unidirectional form of communication, where the communication is one-way only.  

### UTP, STP, and FTP Ethernet Cables  
**Unshielded twisted pair (UTP)**  
- The most common and least expensive type of Ethernet cable found in business and home networks. UTP cables offer very basic protection against EMI, RFI, and crosstalk interference.  

**Shielded twisted pair (STP)**  
- Used in environments where electromagnetic interference (EMI), radio frequency interference (RFI), and crosstalk with nearby cables have been identified as a problem for network communications. STP cables uses braided aluminum and/or copper shielding to encase the four twisted pairs underneath the outer jacket.  

**Foiled twisted pair (FTP)**  
- Also used in environments where EMI, RFI, and crosstalk are a problem. An FTP cable uses a thin foil shield that wraps around the bundle of twisted pair wires underneath the outer jacket.  

### Straight-through cable AKA Patch Cables  
 
- A primary type of Ethernet cable used in computer networks. Straight-through cables normally connect computers and routers to hubs and Ethernet switches. Can be identified comparing both ends of the cable to one another. They look the same.  
  - Straight-through cable key:  
    - Computers and routers use:  
      - Pins 1 and 2 - Orange wires for sending data  
      - Pins 3 and 6 - Green wires for receiving data  
    - Hubs and switches use: 
      - Pins 1 and 2 - Green wires for sending data
      - Pins 3 and 6 - Orange wires for receiving data. 

### Crossover Cables  
- Crossover cables are used to connect two computing devices directly to one another. 
  - >EX: An IT Support specialist connects an IT administrator laptop directly to an Enterprise machine (server, switch, router, hub, etc.) and is used to update, repair, and perform other administrative tasks on the machine.  
  - A crossover cable can also connect two switches, two hubs, a switch to a hub, two routers, two PCs, or a router to a PC.  
  - They are identified by comparing both ends of the cable to one another. Crossover cable ends will have different patterns in the color order of the twisted pairs. 
    - Crossover Cable Key:
      - Endpoint 1 of the Ethernet Cable:
        - Pins 1 and 2 - Green wires for sending data
        - Pins 3 and 6 - Orange wires for receiving data  
      - Endpoint 2 of the Ethernet Cable:  
        - Pins 1 and 2 - Orange wires for sending data  
        - Pins 3 and 6 - Green wires for receiving data  

## Network Ports and Patch Panels  
Twisted pair network cables are terminated with a plug that takes the individual internal wires and exposes them. The most common plug is known as an RJ 45 or register Jack 45.  
  - Ethernet looking type of cable.  
  - The RJ 45 port mostly have two small LEDs.  
    - The link light will be lit when a cable is properly connected to two devices that are powered on. 
    - The activity light will flash when data is actively transmitted across the cable.  

# The Data Link Layer  
The data link layer abstracts away the need for any other layers to care about the physical layer and what hardware is in use.  
> EX: Your web browser doesn't need to know if it's running on a device connected via twisted pair or wireless, it just needs the underlying layers to send and receive data for it.  
- **Ethernet**  
  - The protocol that is most widely used to send data across individual links is known as ethernet.  
- **Collision Domain**  
  - A network segment where only one device can speak at a time. This is because in a collision domain, all data is sent to all the nodes connected to it. If two computers were to send data across the wire at the same time, this would result in literal collisions of the electrical current representing our ones and zeros, leaving the end result unintelligible.  
    - Ethernet solved this problem by using a technique known as carrier sense multiple access with collision detection. 
      - **Carrier sense multiple access with collision detection (CSMA CD)**  
        - Used to determine when the communications channels are clear and when the device is free to transmit data. If there is no data currently being transmitted on the network, a node will feel free to send data. If it turns out that two more computers end up trying to send data at the same time, the computers detect this collision and stops sending data.  
          - Creates random intervals of time for the computers trying to send data at the same time.  
When a network segment is a collision domain, it means that all devices on the segment receive all communication across the entire segment. This means we need a way to identify which node the transmission was actually for. 
- **Media Access Control Address (MAC)**  
  - A globally unique identifier attached to an individual network interface.  
    - A 48-bit number normally represented by six grouping of two hexadecimal numbers. (16 digits)
      - **Hexadecimal**  
        - Represented by 16 digits. Hexadecimal numbers use A,B,C,D,E,F to represent 10,11,12,13,14 and 15. 
        - **Octet**  
          - Any number that can be represented by 8-bits. 
![Octet](https://user-images.githubusercontent.com/123623728/233517990-d9d35f64-99c8-42e4-8c18-b3911a241195.png)  
  - A MAC address is split into two sections:
    - **Organizationally Unique Identifier (OUI)**  
      - The first 3 octets of a MAC address are known as the organizationally unique identifier or OUI. 
        - These are assigned to individual hardware manufacturers by the IEEE or the Institute of Electrical and Electronics Engineers.  
          - You can always identify the manufacturer of a network interface by its MAC address.  
    - The last 3 octets of a MAC address can be assigned in any way that the manufacturer would like, with the condition that they only assign each possible address once to keep all MAC addresses globally unique. 

>Ethernet uses MAC addresses to ensure that the data it sends has both an address for the machine that sent the transmission, as well as the one the transmission was intended for.  

### Unicast, Multicast, and Broadcast  
- **Unicast**  
  - A transmission that is always meant for just one receiving address.  
    - If the least significant bit in the first octet of a destination address is set to zero, it means that the ethernet frame is intended for only the destination address.  
      - This means that the information would be sent to all devices on the collision domain, but the only one that receives it is the one that it is intended to.  
- **Multicast**  
  - If the least significant bit in the first octet of a destination address is set to 1.  
    - It is sent to all devices, but will be accepted or discarded by each device depending on criteria aside form their own hardware MAC address.  
- **Broadcast**  
  - IT is sent to every single device on a LAN. 
    - The ethernet broadcast address is all F's.
    - Ethernet broadcast is used so that the devices can learn more about each other.  

### Dissecting an Ethernet Frame  
- **Data Packet**  
  - An all-encompassing term that represents any single set of binary data being sent across a network link.  
    - Data packet isn't tied to any specific layer or technology, it represents a concept, one set of data being sent from point A to point B. Data packets at the ethernet level are known as Ethernet Frames. 
      - **Ethernet Frames**  
        - A highly structured collection of information presented in a specific order.  
          - All sections of the structure is mandatory and most of them are a fixed size. 
![image](https://user-images.githubusercontent.com/123623728/233526168-92530379-fadf-4025-8613-a169473ddcf1.png)

          - 1) **Preamble**  
            - 8 bytes (64 bits) and can itself be split into two sections. 
              - The first 7 bytes are a series of alternating ones and zeros. These act partially as a buffer between frames and can also be used by the network interfaces to synchronize internal clocks they use to regulate the speed at which they send data. 
              - The last byte in the preamble is known as the **Start Frame Delimiter (SFD)**  
                - Signals to a receiving device that the preamble is over and that the actual frame contents will now follow.  
          - 2) **MAC address**  
            - The hardware address of the intended person
          - 3) **Source MAC address**  
            - Where the frame originated from.  
          - 4) **Ether-type field**  
            - 16 bits long and used to describe the protocol for the contents of the frame. 
          - 4)**? VLAN Header**  
            - You can also find a VLAN Header instead of the Ether-type field. 
            - It indicates that the frame itself is a VLAN Frame. If a VLAN header is present, the Ether-type field follows it.  
              - **Virtual LAN Frame VLAN**  
                - A technique that lets you have multiple logical LANs operating on the same physical equipment.  
                - Any frame with a VLAN tag will only be delivered out of a switch interface configured to relay that specific tag. This way, you can have a single physical network that operates like it's multiple LANs.  
                  - >EX: You might see a company's IP phones operating on one view LAN while all desktops operate on another.  
          - 5) **Data payload**  
            - The actual data being transported, which is everything that isn't a header.  
            - The payload can be anywhere from 46-1500 bytes long. This contains all of the data from higher layers, such as the IP, transports, and application layers that are being transmitted.  
          - 6) **Frame Check Sequence**  
            - A 4-byte (32-bit) number that represents a checksum value for the entire frame.  
              - Checksum: is the value that represents how many bytes/bits are being transmitted.  
                - This checksum value is calculated by performing what's known as a cyclical redundancy check against the frame.  
                  - **Cyclical Redundancy Check (CRC)**  
                    - An important concept for data integrity, and is used all over computing, not just network transmissions. 
                    -  It is a mathematical transformation that uses polynomial division to create a number that represents a larger set of data. Anytime CRC is performed against a set of data, you should end up with the same checksum number. Making sure it's not corrupt data.  

When a device gets ready to send an Ethernet frame, it collects all the information listed above with the MAC address, data payload, etc.. and it performs a CRC against that data. It will result with a checksum number as the frame check sequence.
The data is sent through and the receiving side will perform a CRC against that data to make sure the checksum matches the checksum in the frame check sequence field. If it's not the same, the data will be thrown out. 
Ethernet itself only reports on data integrity, not data recovery.  