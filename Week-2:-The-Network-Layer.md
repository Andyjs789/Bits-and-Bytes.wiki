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
    - 