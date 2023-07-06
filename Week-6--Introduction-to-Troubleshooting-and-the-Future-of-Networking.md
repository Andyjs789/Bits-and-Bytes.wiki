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
    - A technological approach where computing resources are provisioned in a shareable way so that lots of users get what they need, when they need it. 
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

