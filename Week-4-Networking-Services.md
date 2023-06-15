# Name Resolution 

## DNS 

A DNS server is the fourth and final part of the standard modern network configuration. These are almost always the four things that must be configured for a host to operate on a network in an expected way. 

**Domain Name System (DNS)**  
- A global and highly distributed network service that resolves strings of letters into IP addresses for you. 
  - It's the phonebook for the internet, it translates domain names to IP addresses so browsers can load Internet resources. 
  - Allows administrative changes to happen behind the scenes without an end-user having to change behavior or notice. 
    - >EX: If they have to move their web server to a new data center, they can just change the IP domain name and make it so that the Domain name stays the same when people search for it, but the IP will be different. 
  - Globally DNS let's organizations decide if you're in the region, resolve the domain name to this IP. If you're in this other region, resolve this domain to this other IP. 
**Domain Name** 
- It's the unique name that appears after the @ sign in email addresses, and after www. in web addresses. For instance, the domain name example.com might translate to the physical address 198.102. 434.8. 

## The Many Steps of Name Resolution 

**Name Resolution** 
  - The process of using DNS to turn a domain name into an IP address. 
**Five Primary Types of DNS Servers** 
  - **Caching name servers** 
    - Purpose is to store known domain name lookups for a certain amount of time.
  - **Recursive name servers** 
    - Performs full DNS resolution requests 
      - Basically like someone using a phonebook to find the IP. 
        - >EX of Caching/Recursive: Two computers are present on the same network. Computer A searches for www.facebook.com and the Caching/recursive name server looks for the IP address that is the domain name of facebook.com. When it finds the IP it is then Cached/stored. When Computer B is searching for www.facebook.com, the name server already has it cached from the previous search, and since they are on the same network the system does not have to do a search and gives it immediately.  
      - **Full Recursive Resolution**  
![image](https://github.com/Andyjs789/Bits-and-Bytes/assets/123623728/7a806c86-bcf2-4ed1-90cc-26f431a05824) 
        - The first step is to contact a root name server. 
          - There are 13 root name servers. 
            - Their responsibility is to direct queries toward the appropriate TLD name server. 
            - The 13 root servers were distributed to specific geographic regions, but now they're distributed across the globe via Anycast.
              - **Anycast** 
                - an IP network addressing scheme that allows multiple servers to share the same IP address, allowing for multiple physical destination servers to be logically identified by a single IP address. 
          - The root server will respond with the DNS look up with the TLD name server. Redirected to TLD name server. 
          - The TLD name servers will respond again with a redirect, this time informing the computer performing the name lookup with what authoritative name server to contact. 
          - Finally the DNS lookup (Conversion of Domain name to IP) would be redirected at the to whomever the authoritative server is for the website you're looking for and return with the actual Ip of the server. 
  - **Root name servers**  
    - a name server for the root zone of the Domain Name System (DNS) of the Internet. It directly answers requests for records in the root zone and answers other requests by returning a list of the authoritative name servers for the appropriate Top-level domain (TLD). The root name servers are a critical part of the Internet infrastructure because they are the first step in resolving human-readable host names into IP addresses that are used in communication between Internet hosts. 
      - **Top-Level Domain (TLD)** 
        - The last portion of a domain name. 
          - >EX: www.facebook.com, the TLD would be .com 
  - **TLD name servers**  
    - Maintains information for all the domain names that share a common domain extension, such as .com, . net, or whatever comes after the last dot in a URL. 
      ->EX: A .com TLD nameserver contains information for every website that ends in '.com'.
  - **Authoritative name servers** 
    - Responsible for the last two parts in the Domain Name.
      - so it would be weather.com out of the www.weather.com. 
        - It would point a lookup at the authoritative server for weather.com, which would be controlled by the weather channel. 
**Time to Live (TTL)** 
  - A value, in seconds, that can be configured by the owner of a domain name for how long a name server is allowed to cache an entry before it should discard it and perform a full resolution again. 
  - All domain names in the global DNS system have a TTL. 
    - TTLs for most parts are the length of a few minutes to a few hours, although there are still some servers that require longer TTL. 

## DNS and UDP  

DNS is a great example of an application layer service that uses UDP for the transport layer instead of TCP. 
Because UDP is connectionless (has no set up or tear down of connection) there is a lot less traffic that needs to be transmitted. 
**DNS lookup with TCP** 
- Every request would need to be responded with an ACK. 
- Would need to set up a three way handshake and get the ACK for the website I'm looking for. That creates 5 packets. 
- Needing another three way handshake and the ACK with the responses from the 13 root servers, it would be at 16 and continuing it on with the pattern, it would end with 44 packets minimum for a fully recursive DNS request to be fulfilled via TCP. 
**DNS look up with UDP** 
- One packet to the local name server. 
- The name server sends the information to the root server and it sends it back totaling 3. 
- Following it going to the TLD name server totaling to 5, then it goes to the authority of name server which sends a response containing the IP of the server for 7.
- Then it gives it to the User totaling 8 instead of 44. 
When it comes to error recovery, UDP doesn't have any. The DNS resolver just asks again if it doesn't get a response. Because UDP doesn't need confirmations and just sends data, it will just resend the data if asked. 

## Resource Record Types  
-**A Record**
  - Uses a domain name to find the IP address of a computer connected to the internet. The A in A record stands for Address. 
    -A single "A Record" is configured for a single domain name, but a single domain name can have multiple "A Records."
-**DNS Round Robin**  
  - A concept that involves iterating over a list of items one by one in an orderly fashion. 
    - >EX: Four A records for Microsoft: 10.1.1.1, 10.1.1.2, 10.1.1.3, 10.1.1.4
      - >When a DNS resolver performs a look up of Microsoft, all four IPs are given. They would take the 1.1.1 first then the next person needing an IP will get the 10.1.1.2 as the order will shift and the 1.1.1 will go to the back of the line.  
- **Quad A Record**
  - Very similar to the A record, but instead returns an IPv6 address instead of an IPv4. 
- **CNAME Record** 
  - Used to redirect traffic from one domain to another.
  - A Canonical Name or CNAME record is a type of DNS record that maps an alias name to a true or canonical domain name.
    - >EX: CNAME Record for www.Microsoft.com would be Microsoft.com without the WWW. By configuring a CNAME for Microsoft.com, it will automatically redirect you to www.Microsoft.com. 
  - CNAME allows the changes to effect all of the CNAMEs attached to the domain name. 
    - >EX: If Microsoft's IP address changed, instead of having 4 separate "A Record" where you would have to individually change for Microsoft's new IP; You could just configure the CNAMEs and when you change the IP it is automatically done for the 4 other CNAMEs. 
    - >EX2: But if the underlying IP address ever changes, we need to change it in two places, the A records for both microsoft.com and www.microsoft.com. By setting up a CNAME that points microsoft.com at www.microsoft.com, you'd only have to change the A record for www.microsoft.com. 
- **Mail Exchange (MX) Record** 
  - Used in order to deliver email to the correct server. Directs all mail traffic to get into the right location and avoids all other traffic. 
- **Service (SRV) Record** 
  - Used to define the location of various specific services. 
  - Similar to MX but can be defined to return the specifics of many different service types. 
    - >EX: Cal Dave, which is a calendar and scheduling service. 
- **Text (TXT) Record** 
  - Originally intended to be used only for associating some descriptive text with a domain name for human consumption. 
    - Used to leave notes or messages that people could discover and read to learn more about arbitrary specifics of your network. 

## Anatomy of a Domain Name  

- **The Internet Corporation for Assigned Names and Numbers (ICANN)** 
  - Sister organization of the IANA, and together they helped define and control both the global IP spaces along with the global DNS system. 
    - **IANA** 
      - Internet Assigned Numbers Authority, is an administrative function of the Internet that keeps track of IP addresses, domain names, and protocol parameter identifiers that are used by Internet standards. 
- **Domain**
  - Used to separate different Domain names. It moves from a TLD name server, to an authoritative name server. 
    - **Authoritative Server** 
      - The last two: www.'GOOGLE.COM' 
- **Sub Domain/Host Name**
  - The first part: 'WWW'.google.com
- **Fully Qualified Domain Name (FQDN)**  
  - When you combine all of these parts together (Sub Domain, Domain, TLD) 
- **Registrar**
  - A company that has an agreement with ICANN to sell unregistered domain names. 
DNS can technically support up to 127 levels of domain in total, for a single fully qualified domain name. 
Each individual section can only be 63 characters long for a Domain name and a complete FQDN is limited to a total of 255 characters. 

## DNS Zones  

An Authoritative name server is responsible for a specific DNS Zone. 
- **DNS Zones** 
  - Allow for easier control over multiple levels of a domain. 
  - A DNS zone is an administrative space which allows for more granular control of DNS components, such as authoritative nameservers. The domain name space is a hierarchical tree, with the DNS root domain at the top. 
    - >EX: Let's imagine a large company that owns the domain, largecompany.com. This company has offices in Los Angeles, Paris, and Shanghai. Let's say each office has around 200 people with their own uniquely named desktop computer. This would be 600A records to keep track of if it was all configured as a single zone. What the company could do instead is split up each office into their own zone. Now we can have *la.largecompany.com*, *pa.largecompany.com*, and *sh.largecompany.com* as subdomains, each with their own DNS zone. A total of four authoritative name servers would now be required for the setup. One for largecompany.com and one for each of the sub domains. 
- **Zone Files** 
  - Simple configuration files that declare all resource records for a particular zone. 
  - Has to contain an SOA 
    - **Start of Authority (SOA)** 
      - A start of authority (SOA) record includes administrative information about your zone, as defined by the domain name system (DNS). Anytime you set up a new zone, you'll need a new SOA record. And any time you transfer one DNS zone to another, you'll need that record too. 
- **NS Records**
  - Indicate other name servers that might also be responsible for this zone. 
  - NS stands for 'nameserver,' and the nameserver record indicates which DNS server is authoritative for that domain (i.e. which server contains the actual DNS records). Basically, NS records tell the Internet where to go to find out a domain's IP address. 
- **Reverse Lookup Zone Files** 
  - These let DNS resolvers ask for an IP and get the FQDN associated with it returned. 
  - These files are the same as zone files, except instead of A and Quad A records which resolve names to IPs, you'll find mostly pointer resource record declarations (PTR).
    - **Pointer Record (PTR)**
      - Resolves an IP to a name. 

# Dynamic Host Configuration Protocol  
Every single computer on a modern TCP IP-based networks needs to have at least four things specifically configured:
- IP Address
- Subnet mask for the local network
- Primary gateway
- Name server 
Out of these four, the subnet mask, the primary gateway, and DNS server are about the same on about every node on the network BUT the IP address needs to be different on every single node on the network. This is where DHCP comes in.
- **Dynamic Host Configuration Protocol (DHCP)** 
  - An application layer protocol that automates the configuration process of hosts on a network. 
  - It automatically provides an Internet Protocol (IP) host with its IP address and other related configuration information such as the subnet mask and default gateway. 
  - Using DHCP, you can configure a range of IP addresses that's set aside for these client devices. This ensures that any of these devices can obtain an IP address when they need one. But solves the problem of having to maintain a list of every node on the network and its corresponding IP. 
- Standard ways that DHCP can operate:
  - **Dynamic Allocation** 
    - A range of IP addresses is set aside for client devices and one of these IPs is issued to these devices when they request one. Under a dynamic allocation, the IP of a computer could be different almost every time it connects to the network. 
  - **Automatic Allocation**
    - Very similar to dynamic allocation in that a range of IP addresses is set aside for assignment purposes. The difference lies in that the DHCP server is asked to keep track of which Ips is assigned to each device, having the DHCP server assigning the same IP to the same machine as much as possible. 
  - **Fixed Allocation** 
    - Requires a manually specific list of MAC address and their corresponding IPs. 
      - When a computer requests an IP, the DHCP server looks for its MAC address in a table and assigns the IP that corresponds to that MAC address. If the MAC address isn't found, the DHCP server might fall back to automatic or dynamic allocation, or it might refuse to assign an IP altogether. This can be used as a security measure to ensure that only devices that have had their MAC address specifically configured at the DHCP server will ever be able to obtain an IP and communicate on the network, similar to whitelisting. 
- **Network Time Protocol (NTP)** 
  - Used to keep all computers on a network synchronized in time. 
  - An NTP client receives time data from one or more connected servers and uses that time data to compute a phase or frequency correction to apply to the local clock. If the time correction is only a slight change, the correction is applied gradually (called slewing) in order to avoid clock jumps.   

## DHCP in Action  
- **DHCP Discovery** 
  - The process by which a client configured to use DHCP attempts to get network configuration information. 
  - The message contains an identifier unique to the client (typically the MAC address). The message might also contain other requests, such as requested options (for example, subnet mask, domain name server, domain name, or static route). The message is sent out as a broadcast. 
  - The DHCP discovery has 4 steps. 
    - **Server Discovery step** 
      - The DHCP client sends what's known as a DHCP discover message out onto the network, but since it doesn't have an IP and it doesn't know the IP of the DHCP server, a specially crafted broadcast message is formed instead. 
    - ![image](https://github.com/Andyjs789/Bits-and-Bytes/assets/123623728/dd245812-eeb4-4ef2-a4d8-63f65897294f)  
      - DHCP listens on UDP port 67 and DHCP discovery messages are always sent from UDP port 68. The DHCP discover message is encapsulated in a UDP datagram with a destination port of 67 and a source port of 68. This is then encapsulated inside of an IP datagram with a destination IP of 255.255.255.255 and a source IP of 0.0.0.0. This broadcast message would get delivered to every node on the local area network, and if a DHCP server is present, it would receive this message. Next, the DHCP server would examine its own configuration and would make a decision on what, if any, IP address to offer to the client. This will depend on if it's configured to run with dynamic, automatic or fixed address allocation. The response would be sent as a DHCP offer message with a destination port of 68, a source port of 67, a destination broadcast IP of 255.255.255.255, and its actual IP as the source. Since the DHCP Offer is also a broadcast, it would reach every machine on the network. The original client would recognize that this message was intended for itself. This is because the DHCP offer has the field that specifies the MAC address of the client that sent the DHCP discover message. The client machine would now process this DHCP offer to see what IP is being offered to it. Technically, a DHCP client could reject this offer.  the DHCP client would respond to the DHCP offer message with a DHCP request message. This message essentially says, yes, I would like to have an IP that you offered to me. Since the IP hasn't been assigned yet, this is again sent from an IP of 0.0.0.0 and to the broadcast IP of 255.255.255.255. Finally, the DHCP server receives the DHCP request message and respond with a DHCPACK or DHCP Acknowledgement message. This message is again sent to a broadcast IP of 255.255.255.255, and with a source IP corresponding to the actual IP of the DHCP server. Again, the DHCP client would recognize that this message was intended for itself by inclusion of its MAC address in one of the message fields. The networking stack on the client computer can now use the configuration information presented to it by the DHCP server to set up its own network layer configuration. At this stage, the computer that's acting as the DHCP client should have all the information it needs to operate in a full-fledged manner on the network it's connected to. 
        - All of this configuration is known as **DHCP lease**, as it includes an expiration time. A DHCP lease might last for days or only for a short amount of time.

# NAT  
- **Network Address Translation (NAT)**  
  - A technique instead of a defined standard. 
    - NAT is a method to translate a private to public IP address or in some cases a Private to Private IP addresses.  
      - Allows the gateway to rewrite the source IP of an outgoing IP datagram while retaining the original IP in order to rewrite the response. 
      - The reasons for this method ranges from security safeguards to preserving the limited amount of available IPV4 space. 
  - NAT in action
    - Computer A wants to send Computer B a datagram. They are on two different IPs. 
    - The datagram gets to the router and the router changes the source of the IP. 
    - Computer B responds and when it does, the router will again change the source IP of Computer B when it is sent to Computer A. 
NAT is hiding the IP of Computer A from Computer B and vise versa. 
  - This is known as **IP masquerading**. 
    - With this, You could have hundreds of computers all having their IPs hidden and when this happens, it's known as **one-to-many NAT**.  

## NAT and the Transport Layer  
  - With one-to-many NAT, we have hundreds or possible thousands of responses all directed at the same IP and the router at this IP needs to figure out which responses go to which computer. 
    - **Port Preservation** 
      - A technique where the source port chosen by a client is the same port used by the router. 
        -> Ex: A computer is trying to make an outbound connection and has chosen a random port form the ephemeral ports ranging from 49,152 - 65,535, lets say 51,300. Once this outbound connection gets to the router, it performs network address translation and places its own IP in the source address field of the IP datagram, but it leaves the source port in the TCP datagram the same, and stores this data internally in a table. This way, when the traffic returns to the router on port 51,300, the router knows it is going to that specific computer. If TWO of the same ports have are trying to be in use, the second will be given a different port. 
    - **Port Forwarding** 
      - A technique where specific destination ports can be configured to always be delivered to specific nodes. 
        - ![dsfas](https://github.com/Andyjs789/Bits-and-Bytes/assets/123623728/afd4d11d-5adc-4354-9ec3-57694bf66f51)  
        - Let's say there's a web server configured with an IP of 10.1.1.5. With port forwarding, no one would even have to know this IP. Prospective web clients would only have to know about the external IP of the router, let's say it's 192.168.1.1. Any traffic directed at port 80 on 192.168.1.1 would get automatically forwarded to 10.1.1.5. Response traffic would have the source IP rewritten to look like the external IP of the router. This technique not only allows for IP masquerading, it also simplifies how external users might interact with lots of services all run by the same organization. 

## Regional internet registries (RIRs)  
IANA assigns IP address blocks to the five regional internet registries (RIRs). An RIR is an organization that manages internet number resources within a geographical region. IANA is responsible for assigning address blocks to five Regional Internet Registries (RIRs):

AFRINIC - Africa

ARIN - USA, Canada, and parts of the Caribbean

APNIC - Most of Asia, Australia, New Zealand, and Pacific Island nations

LACNIC - Central America, South America, and the remaining parts of the Caribbean not covered by ARIN

RIPE - Europe, Russia, Middle East, and portions of Central Asia

Your computer gets its IP address directly from an RIR, not the IANA.

# VPNs and Proxies  
**Virtual Private Networks (VPN)** 
- The opportunity to establish a protected network connection when using public networks. VPNs encrypt your internet traffic and disguise your online identity. This makes it more difficult for third parties to track your activities online and steal data. 
- They are a tunneling protocol, which means they provision access to something not locally available. 
-> EX: The employee could use a VPN client to establish a VPN tunnel to their company network. This would provision their computer with what's known as a virtual interface with an IP that matches the address space of the network they've established a VPN connection to. By sending data out of this virtual interface, the computer could access internal resources, just like if it was physically connected to the private network. Most VPNs work by using the payload section of the transport layer to carry an encrypted payload that actually contains an entire second set of packets, the network, the transport, and the application layers of a packet intended to traverse the remote network. Basically, this payload is carried to the VPN's endpoint where all the other layers are stripped away and discarded. Then the payload is unencrypted, leaving the VPN server with the top three layers of a new packet. This gets encapsulated with the proper data link layer information and sent out across the network. This process is completed in the inverse in the opposite direction. 
-> Another EX: VPNs can also be used to establish site-to-site connectivity. Conceptually, there isn't much difference between how this works compared to our remote employees situation. It's just that the router, or sometimes a specialized VPN device on one network, establishes the VPN tunnel to the router or VPN device on another network. This way, two physically separated offices might be able to act as one network and access network resources across the tunnel. 

# Proxy Service  
**Proxy Service** 
  - A system or router that provides a gateway between users and the internet. Therefore, it helps prevent cyber attackers from entering a private network. It is a server, referred to as an "intermediary" because it goes between end-users and the web pages they visit online.  
  - It doesn't refer to any specific implementation. Proxies exist at almost every layer of our networking model. There are dozens and dozens of examples of proxies you might run into during your career.
    - Benefits: 
      - Anonymity, Security, Content filtering, Increased performance. 
**Web Proxy** 
  - Built for web traffic. 
    ->EX: Twitter might decide that accessing Twitter during work hours reduces productivity. By using a web proxy, they can direct all web traffic to it, allow the proxy to inspect what data is being requested and then allow or deny this request depending on what site is being accessed. 
**Reverse Proxy** 
  - A server that sits in front of web servers and forwards client (e.g. web browser) requests to those web servers. Encrypting and decrypting data is a process that can take a lot of processing power. Reverse proxies are now implemented in order to use hardware built specifically for cryptography to perform the encryption and decryption work so that the web servers are free to just serve content. 

# Module 4 Glossary  
**A record**: The most common resource record, used to point a certain domain name at a certain IPv4 IP address

**Anycast**: A technique that's used to route traffic to different destinations depending on factors like location, congestion, or link health

**Automatic allocation**: A range of IP addresses is set aside for assignment purposes

**Caching and recursive name servers**x: They are generally provided by an ISP or your local network, and their purpose is to store domain name lookups for a certain amount of time

**CNAME**: A resource record used to map one domain to another

**DHCP discovery**: The process by which a client configured to use DHCP attempts to get network configuration information

**Domain Name System (DNS)**: A global and highly distributed network service that resolves strings of letters, such as a website name, into an IP address

**DNS zones**: A portion of space in the Domain Name System (DNS) that is controlled by an authoritative name server

**Domain**: Used to demarcate where control moves from a top-level domain name server to an authoritative name server

**Domain name**: A website name; the part of the URL following www.

**Dynamic allocation**: A range of IP addresses is set aside for client devices and one of these IPs is issued to these devices when they request one

**Fixed allocation**: Requires a manually specified list of MAC address and the corresponding IPs

**Fully qualified domain name**: When you combine all the parts of a domain together

**IP masquerading**: The NAT obscures the sender's IP address from the receiver

**MX record**: It stands for mail exchange and this resource record is used in order to deliver email to the correct server

**Name resolution**: This process of using DNS to turn a domain name into an IP address

**Network Address Translation (NAT)**: A mitigation tool that lets organizations use one public IP address and many private IP addresses within the network

**NS record**: It indicates other name servers that may also be responsible for a particular zone

**NTP servers**: Used to keep all computers on a network synchronized in time

**Pointer resource record**: It resolves an IP to a name

**Port forwarding**: A technique where specific destination ports can be configured to always be delivered to specific nodes

**Port preservation**: A technique where the source port chosen by a client, is the same port used by the router

**Proxy service**: A server that acts on behalf of a client in order to access another service

**Quad A (AAAA) record**: It is very similar to an A record except that it returns in IPv6 address instead of an IPv4 address

**Recursive name servers**: Servers that perform full DNS resolution requests

**Reverse lookup zone files**: They let DNS resolvers ask for an IP, and get the FQDN associated with it returned

**Reverse proxy**: A service that might appear to be a single server to external clients, but actually represents many servers living behind it

**Round robin**: It is a concept that involves iterating over a list of items one by one in an orderly fashion

**SRV record**: A service record used to define the location of various specific services

**Start of authority**: A declaration of the zone and the name of the name server that is authoritative for it

**Top Level Domain (TLD)**: The top level of the DNS or the last part of a domain name. For example, the “com” in www.weather.com

**Time-To-Live field (TTL)**: An 8-bit field that indicates how many router hops a datagram can traverse before it's thrown away

**Two-factor authentication**: A technique where more than just a username and password are required to authenticate. Usually, a short-lived numerical token is generated by the user through a specialized piece of hardware or software

**TXT record**: It stands for text and was originally intended to be used only for associating some descriptive text with a domain name for human consumption

**Types of DNS servers**: There are five primary types of DNS servers; caching name servers, recursive name servers, root name servers, TLD name servers, and authoritative name servers

**Virtual Private Network (VPN)**: A technology that allows for the extension of a private or local network, to a host that might not work on that same local network

**Zone Files**: Simple configuration files that declare all resource records for a particular zone