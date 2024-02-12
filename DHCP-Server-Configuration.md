In this lab we configured the Windows Server Core 2019 to be a DHCP server.

I started by going into the Server Manager in ad02 and installing the server role DHCP on fs01 and the feature DHCP Server Tools on ad02. Once those had installed I completed the DHCP configuration and authorized the DHCP server in AD DS. Then I opened the DHCP management console to configure it. I created a new scope by right clicking on IPv4 and selecting New Scope. In the wizard I entered the IP range that I wanted and the default gateway.

Once the DHCP server was set up I went to wks02 to test this. I had initially set WKS02 to use a static address so I changed this to obtain one automatically and then ran the command `ipconfig /all` in Powershell. This showed that wks02 had been assigned an IP address and the DHCP server was listed with the IP address of fs01 so I was able to conclude this was properly configured.
