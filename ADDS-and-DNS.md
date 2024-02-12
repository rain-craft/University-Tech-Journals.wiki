[DNS](https://www.cloudflare.com/learning/dns/what-is-dns/)

[ADDS](https://jumpcloud.com/blog/ad-ds)

### Working Notes

***

This week we configured a Windows Server 2019 VM to work as a Domain Controller and DNS server.

My first step was to set the IP address and change the hostname. Once the computer had rebooted I installed Active Directory Name Services and made the server a domain controller. I then created a new forest which I named rain.local. Once that was installed I created an entry for the firewall (fw-01) in the forward lookup zone in the DNS manager. The pointer record for this could not be created as there was no reverse look up zone. So, I created a new zone in the Reverse Lookup Zone with a network ID of `10.0.5` so that all IP addresses in the `10.0.5.0/24` Network had a reverse primary lookup. The entries for the server and firewall did not show up in the Reverse Lookup Zone until I edited their entries and unchecked the box to update the associate pointer, hit apply, rechecked the box, and hit apply again.

After that it was time to create some named domain users. I went to the Active Directory Users and Computers and created two new users. The first was a regular (non-privileged) account named rain.hutcheon. The second was an administrator account named rain.hutcheon-adm.

Finally, I added the Windows Workstation (wks-01) to the domain. Once the computer had rebooted I tried logging into the workstation with the credentials for the regular domain account. I was able to login and on the workstation I performed some more tests to verify that everything had been configured properly. I ran the command `nslookup 10.0.5.2` to perform a reverse DNS lookup on the IP address of the firewall. This returned the name of the domain, fw01-rain.rain.local, and its IP address 10.0.5.2. After I had verified that I could do the lookup by IP address, I tried doing it by domain name. I ran the command `nslookup fw01-rain` which returned the same data as the first query. The name fw01-rain.rain.local, and the IP address 10.0.5.2. I then performed a query for the domain's DNS server. I ran the command `nslookup rain.local` which returned the name of the server, rain.local and the server's IP address 10.0.5.5. I was able to conclude from these tests that I had configured the server correctly because I was able to do a DNS lookup by IP address and domain name.

### DNS

***


DNS or Domain Name System is the protocol that maps IP addresses to their domain name. It runs on port 53 for both UDP and TCP. UDP is the prefered protocol for DNS queries but queries that are over 512 bytes or for tasks such as a zone transfer TCP is used.

### Syntax

Domain names consist of labels that are separated by dots, each of which can contain up to 63 characters. The rightmost label is the top-level domain (TLD). Each label to the left of the TLD is known as a subdomain of the label to its right.

For example, with the url https://my.champlain.edu/ "my" is a subdomain of "champlain" which is a domain under the top level domain ".edu".

### DNS Resolution

DNS queries sent to a DNS resolver, also known as a recursive resolver. The resolver receives a hostname and tracks down the corresponding IP address.

First the resolver checks its local cache. If it's not found there then the resolver sends a query to the root name server for that domain.

The root name server responds with the address of the top level domain name server for that domain (eg. .com or .edu).

Then, the resolver makes a request to that TLD. The TLD responds with the IP address of the authoritative name server for that domain.

Finally, the DNS resolver queries the authoritative name server. If the domain is valid the authoritative name server returns an IP address to the resolver.

The resolver then provides the IP address to the browser.

### DNS Queries

There are three types of DNS queries: Recursive Query: In this type of a query the DNS server is required to respond with either the requested resource record or an error message.

Iterative Query: In this query if the server cannot find a match for the request it returns the address of another name server. The DNS client can then make a request to the referred name server.

Non-recursive Query: This query is used when the DNS resolver already knows the answer. The resolver either has the record stored in cache or is querying the authoritative name server of that record.

### DNS Records

Some common types of DNS records are:

A Record: This translates domain names into IP addresses. These can only hold IPv4 addresses

AAAA Record: These work the same as A records but are for IPv6 addresses

CNAME Record: This is used when a domain is an alias for another domain. These records contain the alias domain name and the real domain name.

MX Record: This is for defining which servers should handle mail delivery. MX records point to a domain instead of an IP address. Domains with no MX record have mail delivered to the domain on the A record.

NS Record: Standing for name server this record is for identifying which DNS servers are authoritative in a specific zone.

SOA Record: The Start of Authority record holds information on which server supplies data, who the administrator is, and the current version of data for that zone. It also informs you on how many seconds a secondary name server needs to wait before it retries a failed zone transfer or checks for updates.

TXT Record: This record allows domain administrators to put whatever text they want into that DNS record. This is usually used for recording facts about the domain. These are not used for traffic, instead they exist to provide information to outside sources. They are used by email systems to identify if the email is from a trusted source. They can also be used for ownership verification. Some services like google webmaster tools will verify your ownership by checking the TXT record for a randomly generated string. If the record contains it then your control of the domain is confirmed.

### Active Directory Domain Services (ADDS)

***


ADDS is the server role in the Active Directory. It allows admins to manage users and computers on the domain. Servers that host ADDS are domain controllers. An organization can have more than one domain controller. Each domain controller can store a copy of the ADDS for the whole domain.

### Active Directory Components

**Domains:** A collection of users, endpoints, or groups that share the same AD database. There can be multiple sub-domains within each domain. Each sub-domain can also contain its own sub-domains.

**Trees:** A root domain and all of its children domain that share a common name space.

**Forest:** The top level logical container in ADDS. It contains domains, devices, users, and group policies.

**Organization Unit:** The smallest unit that account permissions or group policy settings can be assigned to. An organization unit can contain other organization units in it. All attributes in the organization unit must be from the same domain.``