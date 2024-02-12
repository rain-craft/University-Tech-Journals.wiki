[ARP](https://erg.abdn.ac.uk/users/gorry/course/inet-pages/arp.html)

[NBNS](https://wiki.wireshark.org/NetBIOS/NBNS)

[BOOTP](https://www.rfc-editor.org/rfc/rfc951)

## Working Notes

This week we installed and configured DHCP on the Linux server from last weeks lab.

I began by installing DHCP using the command `sudo yum install dhcp` once it had installed I modified the configuration file with the command `vi /etc/dhcp/dhcpd.conf`. I added the subnet and subnet mask, domain name, domain name server, firewall, and IP address range to the DHCP configuration file and saved it. Following this I started DHCP with the command `systemctl start dhcpd`, then I checked its status with the command `systemctl status dhcpd`. Everything looked good so I moved onto the next step, enabling the service to start at boot. I did this with the command `systemctl enable dhcpd`

Now that DHCP was set up on the server it was time to configure the firewall to allow incoming DHCP requests. I used the command `firewall-cmd --add-service=dhcp --permanent` to add the ports associated with DHCP to the allowed services for the firewall. I then used the command `firewall-cmd --reload` to update the firewall to the exception I had just added. Finally I used the command `firewall-cmd --list-all` to check that it had worked. DHCP showed up under services so I knew it had.

Next, I reconfigured WKS01 to use DHCP instead of a static address. I went into the IPv4 settings and changed the setting to "Obtain an IP address automatically" and "Obtain DNS server address automatically". Following that I ran the command `ipconfig /all` to check that the DHCP server, and IP address were correct.
## Groups, Users, and File Permissions

To add a user you use the command `useradd`. The syntax of this is `useradd username`. After adding a user you can set their password with the `passwd` command. You would do this by entering `passwd username` and then entering the password when prompted.

To create a group you use the command `groupadd groupname`. To add users to the group you use the command `usermod -aG groupname username`

To change which group owns a file or directory you can use the `chgrp` command. The syntax of this command is `chgrp groupname filename`. Using this command, the groupname you put in will become the new group that owns the file or directory.

To learn more about modifying file permissions you can refer to my previous post which discusses how to change file permissions for the user, group and others. https://github.com/rain-craft/University-Tech-Journals/wiki
## Securing SSH

Allowing root login to SSH is a security risk so that was something I wanted to disable on the Linux server. It’s actually very simple to do. There is an ssh configuration file that contains the argument PermitRootLogin. By default this is set to yes. To change that, I edited the file with the command `vi /etc/ssh/sshd_config` and changed the PermitRootLogin from yes to no. Then I saved the file and exited. Next, I needed to restart SSH for the change I made to take effect. To do this I used the command `service sshd restart`. Once SSH had restarted I tried to SSH into the server as the root user and permission was denied.
## Related Items

**ARP: Address Resolution Protocol**

ARP is the protocol that connects the IP address to the computer's physical (MAC) address. This is an important protocol in relation to DHCP because while the IP address will be dynamic and change the physical address will always be the same. ARP is what allows systems to recognize eachother.

In Wireshark the ARP packets are sent out as a broadcast. The first message will be a request for what MAC address corresponds to an IP address. The host of that IP address then responds with an ARP packet that contains their MAC address.

The first packet will contain the IP address of the sender and the target and only the MAC address of the sender. The second packet will contain the IP address and MAC address of both the target and the sender.

**NBNS: NetBIOS Name Service**

NetBIOS is used to identify system names on Windows computers. NBNS provides a similar service to DNS, it translates domain names into IP addresses. On modern computers NBNS isn’t really necessary as DNS can be used and has more capabilities. It is still often used on Windows systems however, so that any legacy computers will be supported. NBNS operates using UDP on port 137, TCP can be used but this is rare.

In Wireshark NBNS packets consist of queries, registration, and deletion. These packets will contain the hostname of the computer the request is about.

**BOOTP: Bootstrap Protocol**

Bootstrap is the precursor to DHCP and is what DHCP built off of. They both use the same ports of 67 and 68.

In Wireshark, the packets may appear similar to DHCP at first however the IP assignment process is different and Bootstrap does not use a 4 message process to assign IP addresses. Instead, Bootstrap uses 2 messages. One part of that difference is that Bootstrap uses boot images as part of its IP address assignment process.

The first packet is a request for an IP address. The server will then respond with the IP address, subnet mask, and gateway address for the client, the IP address and hostname of the Bootstrap server, and the IP address of the server that has a boot image which the client has to load its operating system. When the client receives this packet it connects to the server with the boot image and loads and uses it.

Bootstrap is not often used anymore however in Wireshark you will still see this protocol and terminology as part of DHCP packets.