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
