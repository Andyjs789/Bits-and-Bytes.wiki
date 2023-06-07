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
  - **Root name servers**  
  - **TLD name servers**  
  - **Authoritative name servers** 
**Time to Live (TTL)** 
  - A value, in seconds, that can be configured by the owner of a domain name for how long a name server is allowed to cache an entry before it should discard it and perform a full resolution again. 
  - All domain names in the global DNS system have a TTL. 
    - TTLs for most parts are the length of a few minutes to a few hours, although there are still some servers that require longer TTL. 
