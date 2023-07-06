# Introduction to Troubleshooting and the Future of Networking
## Verifying Connectivity  
### Ping: Internet Control Message Protocol  

When a network error occurs, the device that detects it needs some way to communicate this to the source of the problematic traffic. 

- **Internet Control Message Protocol (ICMP)** 
  - A protocol that devices within a network use to communicate problems with data transmission. Mainly used by a router or remote host. 
    - This could be any number of problems:
      - TTL of a datagram expired and will not resubmit. 
      - A destination is unreachable. 
    - ICMP is mainly used by a router or remote host to communicate why transmission has failed back to the origin of the transmission. 
  - ICMP Packet
    - Field 1 TYPE
      - 8 bits; which specifies what type of message is being delivered. 
        ->EX: Destination unreachable or time exceeded. 
    - Field 2 CODE
      - 8 bits; Indicates a more specific reason reason for the message 
        ->EX: Of the destination unreachable type, there are individual codes for things like destination network unreachable, and destination port unreachable. 
    - Field 3 CHECKSUM
    - 32bit field REST OF HEADER 
      - Optionally used to send more data. 
    - Then it's the data payload for an ICMP packet. 
      - The payload for an ICMP packet exists entirely so that the recipient of the message knows which of their transmissions caused the error being reported. It contains the entire IP header and the first eight bytes of the data payload section of the offending packet. 

ICMP wasn't meant for humans, they were meant for networked computers to interact so that the error message data is sent automatically. There are tools for humans to use. 
  - **PING** 
    - Sends a special type of ICMP message called an *Echo Request*.
      - An echo request just asks if the destination is running. 
        - If they are running, it'll send an ICMP *Echo Reply.* 
      - Every line of output will generally display the address sending the ICMP echo reply and how long it took for the round-trip communications. It will also have the TTL remaining and how large the ICMP message is in bytes. Once the command ends, there will also be some statistics displayed, like percentage of packets transmitted and received, the average round-trip time, and more. 
    - On Linux and macOS the ping command is Control key C and will run until interrupted. 
    - On Windows, only 4 requests will be sent out. 

### Traceroute 

- **Traceroute** 
  - A utility that lets you discover the path between two nodes, and gives you information about each hop along the way. 
    - Traceroute uses the TTL Field by first setting it to 1 for the first packet, then 2 for the second, 3 for the third and so on. By doing this clever little action, Traceroute makes sure that the very first packet sent will be discarded by the first router hop. This results in an ICMP time-exceeded message. The second packet will make it to the second router, the third will make it to the third and so on. This continues until the packet finally makes it all the way to its destination. 
  - Provides a map of how data on the internet travels from its source to its destination.  When you connect with a website, the data you get must travel across multiple devices and networks along the way, particularly routers. 
    - A traceroute works by sending Internet Control Message Protocol ICMP packets, and every router involved in transferring the data gets these packets. The ICMP packets provide information about whether the routers used in the transmission are able to effectively transfer the data. 
    - An Internet Protocol (IP) tracer is helpful for figuring out the routing hops data has to go through, as well as response delays as it travels across nodes, which are what send the data toward its destination. Traceroute also enables you to locate where the data was unable to be sent along, known as points of failure. You can also perform a visual traceroute to get a visual representation of each hop. 
  - Output of Traceroute command
    - On each line, you'll see the number of the hop and the round trip time for all three packets. You will also see the IP of the device at each hop and a host name if Traceroute can resolve one. 
      - On Linux and Mac OS, Traceroute sends UDP packets to very high port numbers. 
      - On Windows, the commands name is *tracert* and defaults to using ICMP echo requests. 
        - Similar Tools: 
          - Linux and Mac OS: mtr 
          - Windows: pathping 
            - These two tools act as long running trace routes. So you can better see how things change over a period of time. Mtr works in real time and will continually update its output with all the current aggregate data about the Traceroute. You can compare this with pathping, which runs for 50 seconds and then displays the final aggregate data all at once. 

## Testing Port Connectivity  

There are many ways to test connectivity between machines at the network layer, but what about the transport layer. 
  - Linux and Mac OS: netcat
    - Command: NC
      - Running nc google.com 80 would try to establish a connection on port 80 to google.com. If the connection fails, the command will exit. If it succeeds, you'll see a blinking cursor waiting for more input. This is a way for you to actually send application layer data to the listening service from your own keyboard. 
      - If curious about the status of a port, Command: -z (zero input output mode) 
        - The -v (Verbose) makes the command output useful to human eyes as opposed to non verbose output, which is better for usage and scripts. 
        - By issuing the Netcat command with the -z and -v flags, the command's output will simply tell you if a connection to the porting question is possible or not.
        - On Windows, Test-NetConnection is a command with some of the similar functionality. If you run Test-NetConnection with only a host specified, it will default to using an ICMP echo request, much like the program ping, but it will display way more data, including the data link layer protocol being used. When you issue Test-NetConnection with the dash port flag, you can ask it to test connectivity to a specific port. 
  - Windows: Test-NetConnection 

## Digging into DNS  
### Name Resolution Tools   

  - **Name Resolution** 
    - Name resolution is the process of associating names and IP addresses, and it's one of the most essential services on a network. People understand descriptive names, but network communications require difficult-to-remember addresses.  
    - The most common tool is known as nslookup. 
      - **nslookup** 
        - Lets users enter a host name and find out the corresponding IP address or domain name system (DNS) record. 
        - You execute the nslookup command with the host name following it, and the output displays what server was used to perform the request and the resolution result. 
          >-EX: You enter nslookup twitter.com and the *A record* would be returned. 
        - Interactive mode:
          - Start with nslookup and an angle will show up for your prompt. 
          - You can also perform some extra configuration to help with more in-depth troubleshooting. While in interactive mode, if you type *server*, then an address, all the following name resolution queries will be attempted to be made using that server instead of the default name server. You can also enter set type equals followed by a resource record type. 
            - By default, nslookup will return *A records*, but this lets you explicitly ask for Quad A or MX, or even text records associated with the host. 
          - If you really want to see exactly what's going on, you can enter set debug. This will allow the tool to display the full response packets, including any intermediary requests and all of their contents. Warning, this is a lot of data and can contain details like the TTL left if it's a cached response all the way to the serial number of the zone file the request was made against.

### Public DNS Servers  

  - An ISP almost always gives you access to a recursive name server as part of the service it provides. 
    - There are two types of DNS servers: authoritative and recursive. Authoritative nameservers are like the phone book company that publishes multiple phone books, one per region. Recursive DNS servers are like someone who uses a phone book to look up the number to contact a person or company. 

  - Most businesses also run their own DNS servers. In the very least, this is needed to resolve names of internal hosts. Anything from naming a computer to being able to refer to a printer by a name instead of an IP requires your own name server. A third option is to use a DNS as a service provider. 

  - **Public DNS Servers** 
    - Name servers specifically set up so that anyone can use them for free. 
    - Level 3 communications is one of the largest ISPs in the world.
      - They are the ISP that sell to normal ISPs go to that normally deal with customers. 
      - IP Address for level 3's public DNS servers:  
        - 4.2.2.1 through 4.2.2.6. 
    - Other easy options are IPs for Googles public DNS. 
      - 8.8.8.8 and 8.8.4.4. 
    - Most public DNS servers are available globally through *anycast*. 
      - Anycast is a network addressing and routing method in which incoming requests can be routed to a variety of different locations. 

Always makes sure the name server is run by a reputable company and try to use the name servers provided by your ISP outside of troubleshooting scenarios. Most public DNS servers also respond to ICMP echo request, so there are a great choice for testing general Internet connectivity using ping. 

### DNS Registration and Expiration  

DNS is a global system managed in a tiered hierarchy with ICANN at the top level. Domain names need to be globally unique for a global system like this to work. You can't just have anyone decide to use any domain name. 

  - **Registrar** 
    - A domain name registrar is a business that handles the reservation of domain names as well as the assignment of IP addresses for those domain names.  
      - Originally only a few registrars. 
        - **Network Solutions Inc.** 
          - It was responsible for the registration of almost all domains that weren't county-specific. 
          - Today there are hundreds of companies like this all over the world. 
      - Getting a domain name. 
        - You create an account with the registrar, use their web UI to search for a domain name to determine if it's still available, then you agree upon a price to pay and the length of your registration. 
        - Once you own the domain name, you can either have the registrar's name servers act as the authoritative name servers for the domain, or you can configure your own servers to be authoritative. 

### Host Files 

The original way that numbered network addresses were correlated with words was through hosts files. 

  - **Host Files** 
    - A flat file that contains on each line a network address followed by the host name it can be referred to as. 
      ->EX: A line in a host file might read 1.2.3.4 web server. This means that on the computer where this host file resides, a user could just refer to web server instead of the IP 1.2.3.4. 
    - All modern operating systems, including those that power our phones and tablets, still have hosts files. One reason is because of a special IP address, the Loopback address. 
      - **Loopback Address** 
        - A way to send network traffic to yourself. 
        - For IPv4, the IP address 127.0. 0.1 is called a loopback address. Packets sent to this address never reach the network but are looped through the network interface card only. This can be used for diagnostic purposes to verify that the internal path through the TCP/IP protocols is working. For IPv6 the ::1 is the loopback address. 

Host files are a popular way for computer viruses to disrupt and redirect users' traffic. It's not a great idea to use host files today, but they do have some useful troubleshooting purposes that can be helpful in IT support. Host files are examined before a DNS resolution attempt occurs on just about every major operating system. This lets you force an individual computer to think a certain domain name always points at a specific IP. 

## The Cloud  
### What is the Cloud?  

The definition for the cloud can seem murky, but essentially, it's a term used to describe a global network of servers, each with a unique function. The cloud is not a physical entity, but instead is a vast network of remote servers around the globe which are hooked together and meant to operate as a single ecosystem. 

  - **Cloud Computing**  
    - A technological approach where computing resources are provisioned in a shareable way so that lots of users get what they need, when they need it. A new model in computing where large clusters of machines let us use the total resources available in a better more efficient way. 
    - **Hardware Virtualization**  
      - The method used to create virtual versions of physical desktops and operating systems. It uses a virtual machine manager (VMM) called a hypervisor to provide abstracted hardware to multiple guest operating systems, which can then share the physical hardware resources more efficiently. 
        - **Hypervisor** 
          - A piece of software that runs and manages virtual machines, while also offering these guests a virtual operating platform that's indistinguishable from actual hardware. 
      - **Virtualization** 
        - A single physical machine, called a host, could run many individual virtual instances, called guests. 
    >- Cloud Example: 
![gtfagds](https://github.com/Andyjs789/Bits-and-Bytes/assets/123623728/3a595f9c-de5f-4088-9840-4b772ae7795e)
      >- Let's say you have the need for four servers. First, you need an email server. You've carefully analyzed things and expect this machine will need eight gigs of RAM to function properly. Next, you need a name server. The name server barely needs any resources since it doesn't have to perform anything really computational. But you can't run it on the same physical machine as your email server, since your e-mail server needs to run on Windows and your name server needs to run on Linux. Now, the smallest server configuration your hardware vendor sells is a machine with eight gigabites of RAM. You have to buy another one with those specifications. Finally, you have a financial database. This database is normally pretty quiet and doesn't need too many resources during normal operations. But for your end of month billing processes to complete in a timely manner, you determine the machine would need 32 gigabites of RAM. It has to run on a special version of Linux designed just for the database. The name server can't also run on this machine. You order a server with that much RAM and then a second with the same specifications to act as a backup. In order to run your business this way, you have to purchase four machines with a grand total of 80 gigabites of RAM. That seems pretty outrageous since it's likely that only 40 gigabites of this total RAM will ever be used at one time. Most of the month, you're using much less.  
  >- Instead lets imagine a huge collection of interconnected servers that can host virtualized servers. These virtual instances running on this collection of servers can be given access to the underlying RAM as they need it. Under this model, the company that runs the collection of servers can charge you to host virtual instances of your servers instead of you buying the four physical machines. It could cost much less than what you'd spend on the four physical servers. The benefits of the Cloud are obvious. But let's take it a step further. The Cloud computing company that can host your virtualized instances also offer dozens of other services. Instead of worrying about setting up your own backup solution, you can just employ theirs. It's easy. If you need a load balancer, you can just use their solution. Plus if any underlying hardware breaks, they just move your virtual instance to another machine without you even noticing. To top it all off, since these are all virtual servers and services, you don't have to wait for the physical hardware you ordered to show up, you just need to click a few buttons in a web browser. 

>- ![image](https://github.com/Andyjs789/Bits-and-Bytes/assets/123623728/e13b20c5-4c2d-45cb-ac71-931eeed285d7)  

  - **Public Cloud**  
    - A large cluster of machines run by another company 
  - **Private Cloud** 
    - Takes the same concepts, but instead it's entirely used by a single large corporation and generally physically hosted on its own premises. 
  - **Hybrid Cloud** 
    - A term used to describe situations where companies might run things like their most sensitive proprietary technologies on a private cloud, while entrusting their less-sensitive servers to a public cloud. 

### Everything as a Service  

A term that's being used more often with the rise of cloud computing is "X as a service" where X can stand for a multiple of things. The way cloud has been described so far, would be best described as infrastructure as a service (Iaas). 
  - **Infrastructure as a Service (IaaS)** 
    -  A cloud computing model that provides on-demand access to computing resources such as servers, storage, networking, and virtualization. IaaS is attractive because acquiring computing resources to run applications or store data the traditional way requires time and capital. 
    - Basically that you shouldn't have to worry about building your own network or your own servers, just pay someone else to provide the services. 
      - Because of its speed of deployment, IaaS is a quick and flexible way to build up and take down development and testing environments. 

The cloud has been expanded well beyond infrastructure as a service and the most common are platform as a service and software as a service. 
  - **Platform as a Service (PaaS)** 
    - Abstracts away the server instances you need. 
    - A subset of cloud computing where a platform is provided for customers to run their services. 
    - A complete cloud environment that includes everything developers need to build, run, and manage applications—from servers and operating systems to all the networking, storage, middleware, tools, and more.
  - **Software as a Service (SaaS)** 
    - Abstracts away the physical infrastructure you need  
    - A way of licensing the use of software to others while keeping that software centrally hosted and managed. 
      >- EX: Gmail and Office 365
        - For Gmail, you're essentially entrusting it to handle everything for the email services. 

### Cloud Storage  

Cloud storage is a cloud computing model that enables storing data and files on the internet through a cloud computing provider that you access either through the public internet or a dedicated private network connection. The provider securely stores, manages, and maintains the storage servers, infrastructure, and network to ensure you have access to the data when you need it at virtually unlimited scale, and with elastic capacity. Cloud storage removes the need to buy and manage your own data storage infrastructure, giving you agility, scalability, and durability, with any time, anywhere data access.
Without Cloud Storage, there's the headache of managing a storage array; Hard drives being one of the most frequent components that may experience a malfunction in a system. 

  - Cloud storage providers operate in lots of different geographic regions.
    - This makes it easier to duplicate data across multiple sites, easier to access your data, and when there is a problem or data loss in one region, you can still access your data in a different region. 

You can pay for the storage you need rather than a fixed amount of storage where you won't use all the data. 

## IPv6  
### IPv6 Addressing and Subnetting  

The biggest difference between IPv4 and IPv6 is the number of bits reserved for an address. While IPv4 addresses are 32 bits, meaning there can be around 4.2 billion individual addresses, IPv6 addresses are 128 bits in size (39 long digit number). 

IPv4 addresses are written out in four octets of decimal numbers just to make them a little more readable for humans. But trying to do the same for an IPv6 address just wouldn't work. Instead, IPv6 addresses are usually written out as eight groups of 16 bits each. Each one of these groups is further made up of four hexadecimal numbers. 
  - A full IPv6 address might look something like this. 
    >- EX: 2001:0db8:0000:0000:0000:ff00:0012:3456  
That's still way too long, so IPv6 has a notation method that lets us break that down even more. A way to show how many IPv6 addresses there are is by looking at our example IP. Every single IPv6 address that begins with *2001:0db8 has been reserved for documentation and education or for books and courses just like this one.* That's over 18 quintillion addresses, much larger than the entire IPv4 address space reserved just for this purpose.  
  - Other IPv6 addresses that have a reserved address: 
    - FF00:: is used for multi-cast 
      - **Multicast** 
        - A way of addressing groups of hosts all at once. 
    - FE80:: is used for Link-local unicast addresses. 
      - **Link-local Unicast Addresses** 
        - Allows for local network segment communications and are configured based upon a host's MAC address. 
          - The link-local address are used by an IPv6 host to receive their network configuration, which is a lot like how DHCP works. The host's MAC address is run through an algorithm to turn it from a 48-bit number into a unique 64-bit number. It's then inserted into the address's host ID.

There are two rules when it comes to shortening IPv6 addresses. 
  - You can remove any leading zeroes from the group. 
  - Any number of consecutive groups composed of just zeros can be replaced with two colons. 
    - This can only be applied once, otherwise you couldn't know exactly how many zeroes were replaced by the double colons. 
      - 2001:0db8:0000:0000:0000:ff00:0012:3456 
        - We'll do the first rule and remove all leading zeroes leaving us with: 
          - 2001:db8:0:0:0:ff00:12:3456 
        - Now we apply the second rule 
          - 2001:db8::ff00:12:3456
This approach is very useful with IPv6 loopback addresses. 
  - IPv4 looks like this 127.0.0.1. 
  - IPv6 is 31 zeros with a one at the end, can be condensed to just ::1. 

The first 64 bits (EX: up until the second set of 4 0's) is the network ID and the second 64 bits of any IPv6 address is the host ID. This means that any given IPv6 network has space for over nine quintillion hosts. 

### IPv6 Headers  

![image](https://github.com/Andyjs789/Bits-and-Bytes/assets/123623728/b0dc061b-e1b9-4b3a-b6cc-796002b9d6ca)

  - **Version Field** 
    - A 4-bit field that defines what version of IP is in use. 
  - **Traffic Class Field** 
    - An 8-bit field that defines the type of traffic contained within the IP datagram, and allows for different classes of traffic to receive different priorities. 
  - **Flow Label Field** 
    - A 20-bit field that's used in conjunction with the traffic class field for routers to make decisions about the quality of service level for a specific datagram. 
  - **Payload Length Field** 
    - A 16-bit field that defines how long the data payload section of the datagram is.
  - **Header Field**
    - This is a unique concept to IPv6. 
    - IPv6 addresses are four times as long as IPv4 addresses. That means they have more ones and zeros which means that they take longer to transmit across a link. To help reduce the problems with additional data that IPv6 addresses impose on the network, the IPv6 header was built to be as short as possible. One way to do that is to take all of the optional fields and abstract them away from the IPv6 header itself. 
  - **Next Header Field** 
    - These additional headers are optional, so they're not required for a complete IPv6 datagram. Each of these additional optional headers contain a next header field and allow for a chain of headers to be formed if there's a lot of optional configuration.
    - Next Header indicates the type of extension header(if present) immediately following the IPv6 header. Whereas In some cases it indicates the protocols contained within upper-layer packets, such as TCP, UDP. 
  - **Hop Limit Field** 
    - An 8-bit field that's identical in purpose to the TTL field in an IPv4 header. 
  - **Source and Destination address Fields**
    - Each 128 bits. 

If the next header field specified another header it would follow at this time. If not, a data payload, the same length as specified in the payload length field would follow. 

### IPv6 and IPv4 Harmony  

The only way IPv6 will ever take hold is to develop a way for IPv6 and IPv4 traffic to co-exist at the same time. This would let individual organizations make the transition when they can. An example of how this can work is with IPv4-mapped address space. 
  - **IPv4-Mapped Address Space** 
    - The IPv6 specifications have set aside a number of addresses that can be directly correlated to an IPv4 address. Any IPv6 address that begins with 80 zeros and is then followed by 16 ones, is understood to be part of the IPv4-mapped address space. The remaining 32 bits of the IPv6 address is just the same 32 bits of the IPv4 address it's meant to represent. 
      ->EX: 192.168.1.1 = 0:0:0:0:0:ffff:c0a8:0101  
This gives us ways for IPv4 traffic to travel over an IPv6 network. But more importantly is for IPv6 traffic to have a way to travel over IPv4 networks. This is done through IPv6 tunnels. 
    - **IPv6 Tunnels** 
      - There are tunnel servers on both ends of a connection and they take the IPv6 traffic and encapsulate it within traditional IPv4 datagram. 
        - 3 Types of Tunnels 
          - **6in4/Manual Protocol**
            - Encapsulates IPv6 packets immediately inside an IPv4 packet, without using additional headers to configure the setup of the tunnel endpoints. Setup is configured manually instead. This makes performance predictable and easy to debug. Unfortunately, this protocol often will not function if the host uses network address translation (NAT) technology to map its IPv4 address. This makes the 6in4/manual protocol difficult to deploy.
          - **Tunnel Setup Protocol (TSP)** 
            - Specifies rules for negotiating the setup parameters between tunnel endpoints. This allows for a variety of tunnel encapsulation methods and wider deployment than is possible with the 6in4/manual protocol.
          - **Anything in Anything (AYIYA)** 
            - This was developed for tunnel brokers. Protocol defines a method for encapsulating any protocol in any other protocol. This protocol specifies the encapsulation, identification, checksum, security, and management operations that can be used once the tunnel is established. A key advantage of AYIYA is that it can provide a stable tunnel through an IPv4 NAT. It allows users behind a NAT or a dynamic address to maintain connectivity even when roaming between networks.
      - **IPv6 Tunnel Broker**
        - Companies that provide IPv6 tunneling endpoints for you so that you don't have to introduce additional equipment to your network. 

![image](https://github.com/Andyjs789/Bits-and-Bytes/assets/123623728/d8ca208d-f6d5-47fd-8b14-68d2b01095a6)

## MODULE 6 GLOSSARY 

  - **Cloud computing:** The concept and technological approach of accessing data, using applications, storing files, etc. from anywhere in the world as long as you have an internet connection

  - **Error detection:** The ability for a protocol or program to determine that something went wrong

  - **Error recovery:** The ability for a protocol or program to attempt to fix an error

  - **Flow label field:** 20-bit field that's used in conjunction with the traffic class field for routers to make decisions about the quality of service level for a specific datagram
  - **Hop limit field:** An 8-bit field that's identical in purpose to the TTL field in an IPv4 header

  - **Host file:** It is a flat file that contains, on each line, a network address followed by the host name it can be referred to as

  - **Hybrid cloud:** Used to describe situations where companies might run things like

  - **Hypervisor:** A piece of software that runs and manages virtual machines while also
offering guests a virtual operating platform that's indistinguishable from actual hardware

  - **ICMP:** Internet control message protocol is used by router or remote hosts to communicate error messages when network problems prevent delivery of IP packets

  - **ICMP payload:** Piece of the packet which lets the recipient of the message knows which of their transmissions caused the error being reported

  - **Infrastructure as a Service (IaaS):** A subset of cloud computing where a network and servers are provided for customers to run their services

  - **IPv6 tunnel brokers:** Companies that provide IPv6 tunneling endpoints for you, so you don't have to introduce additional equipment to your network

  - **IPv6 tunnel:** IPv6 tunnel servers on either end of a connection take incoming IPv6 traffic and encapsulate it within traditional IPv4 datagrams

  - **Link-local unicast address:** Allow for local network segment communications and are configured based upon a host's MAC address

  - **Loopback address:** An IP address that always points to itself. This type of address is used to test internal pathing through the TCP/IP protocols

  - **Multicast:** A way of addressing groups of hosts all at once

  - **Next header field:** Defines what kind of header is immediately after this current one

  - **Payload length field:** 16-bit field that defines how long the data payload section of the datagram is

  - **Platform as a service:** A subset of cloud computing where a platform is provided for customers to run their services

  - **Private cloud:** When a company owns the services and the rest of the cloud infrastructure, whether on-site or in a remote data center

  - **Public cloud:** The cloud services provided by a third party

  - **Public DNS servers:** Name servers specifically set up so that anyone can use them for free

  - **Registrar:** An organization responsible for assigning individual domain names to other organizations or individuals

  - **Software as a Service (SaaS):** A way of licensing the use of software to others while keeping that software centrally hosted and managed

  - **Traffic class field:** An 8-bit field that defines the type of traffic contained within the IP datagram and allows for different classes of traffic to receive different priorities

  - **Version field:** First field in an IP header that specifies the version of IP

  - **Virtualization:** A single physical machine called a host runs many individual virtual instances called guests