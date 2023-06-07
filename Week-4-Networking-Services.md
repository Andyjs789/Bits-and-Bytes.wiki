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

## Name Resolution in Practice  
