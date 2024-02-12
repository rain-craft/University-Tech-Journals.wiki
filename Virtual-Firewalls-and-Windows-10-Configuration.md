[tracert](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/tracert)

[DHCP](https://docs.microsoft.com/en-us/windows-server/troubleshoot/dynamic-host-configuration-protocol-basics)

### Working Notes

***

This week we are configuring Windows 10 to communicate with the Internet and configuring our personal firewall that separates our LAN from the class WAN.

I started by modifying the settings on my firewall VM to add a second network adapter I then assign one adapter to the LAN and the second to the WAN. I then booted up the firewall, reassigned the network interfaces, and set their IP address.

Then I worked on configuring my Windows workstation. First I made sure it was connected to the LAN then I changed the name of the workstation and added a local admin account for myself.

After that I modified the IPv4 settings so that the computer was assigned the proper IP address. I then accessed the PfSense firewall page and modified the settings there.

Following that I verified that I had configured things correctly by running the command `ping -c 1 champlain.edu` first on the firewall VM and then on the Windows workstation VM. The ping was successful on both of them. Following that I verified that I had set up my Windows workstation correctly by running the commands `whoami`, `hostname`, and `ipconfig /all`. The purpose of these was to verify that I'd changed the computers name, changed the hostname from its default,and configured the IP address of the computer correctly. I then did one last test to verify that everything was configured correctly and the workstation was able to access the internet by opening up a browser and visiting the site champlain.edu. The site loaded so I was able to conclude that there were no issues.

My last step was using the command `tracert /h 3 champlain.edu` to see how packets were being routed from the private LAN to the WAN.

Tracert is a tool used for determining the path taken to a destination that works by sending out an ICMP echo request to the destination. The request contains a counter (TTL) that is decremented by each router the request passes through. When the TTL reaches 0 the router returns an ICMP time exceeded message.

Tracert starts off by sending an echo request with a TTL count of 1. It then increments that count on each subsequent request until it receives a response or reaches the maximum number of hops. The default maximum is 30 but this can be changed by including `/h` and the desired number of hops.

This tool depends on routers returning a time Exceeded message however, not all do. If a router does not respond with this message a row of asteriks will be displayed for that hop.

### Further Reaserch:

**DHCP**

While configuring the firewall there was the option to use DHCP for the WAN. I wasn't familiar with DHCP was so I did some reaserch to understand what it is, how it works, and when it is or isn't used.

DHCP is a protocol that automatically assigns an IP address, as well as subnet mask and default gateway. The IP address assignment is a 4 packet process. It begins with a DHCPDISCOVER packet being sent from the DHCP client to the DHCP server. The DHCPDISCOVER packet contains data such as the IP version, and network card address.

The DHCP server then responds with a DHCPOFFER packet. This packet contains an IP address the server is offering the client. It can also contain the subnet mask, default gateway, and the length of time the client will have the IP address for.

The client responds to this with a DHCPREQUEST packet. As multiple DHCP servers may have responded with offered IP addresses this packet lets the servers know which IP address is being requested so that other offered addresses can be put back in the pool of available addresses.

Finally the DHCP server responds with a DHCPACK packet. This packet verifies that it is okay to start using the requested IP address.

Since IP addresses are dynamically assigned with DHCP if you are manually assigning IP addresses then you wouldn't use this protocol.

Future Research:

There were several other terms from the lab that I also wasn't familiar with such as DNS and Rfc1918 networks that I intend to research more in the future.