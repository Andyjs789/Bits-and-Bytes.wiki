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

