[Netsh](https://learn.microsoft.com/en-us/windows-server/networking/technologies/netsh/netsh-contexts)
## Working Notes

This week we set up a Windows Server Core 2019 machine to act as a file server.

I started by configuring the machine using the command `sconfig`. I changed the hostname to FS01-rain and set the IP address to 10.0.5.8 then I joined it to the rain.local domain.

Following this I logged onto ad02 and in the Server Manager I installed the feature File Server Resource Manager Tools. Next, I added FS01 as a server on the Server Manager.

After that, I went into the Active Directory Users and Computers. There I created a new parent OU called SYS-255 and three child OUs Computers, Users, and Groups. In users I created two new users, Alice, and Bob. In Groups I made a new global security group called Sales-Users and I added Alice as a member of this group.

Next, I went back to the Server Manager and added new roles to FS01. I installed File Server and File Server Resource Manager to it. Once those were installed I went back to FS01 and ran the command `netsh advfirewall firewall set rule group="Remote File Server Resource Manager Management" new enable=yes` to open the firewall so that the File Server could be managed.

Following that, I went back to AD01 and in the Server Manager under Shares I created a new share for FS01 named Sales. Once it was created I modified the permissions to remove "Everyone access to the Share" and assign the Sales-Users Group to have full permissions to the share.

I then tested the permissions by logging in as Alice and Bob and verifying that Alice, a member of Sales-Users, could access the share and Bob, not a member, couldn't.

Finally, I worked on mapping S:\ to the share that I'd just created \FS01\Sales. I did this by Creating a GPO in the OU SYS255 called Mapped S Drive. I then edited the OU, selected Drive Maps, and created a new Mapped Drive. I entered the location as \fs01-rain\sales and chose S for the drive letter. Then under the Common tab I selected "Run in logged-on user's security context" and "Item-level targeting". After selecting "Item-level targeting" I clicked the 'Targeting..." button. In the Targeting Editor selected New Item-> Security Group then entered the Sales-Users as the group.

Once I had finished editing the OU I logged into wks02 to test it. I ran `gpudate /force` to ensure the new policy was in effect and then logged as Alice and Bob to make sure that Alice could view the S drive and Bob could not.
## Further Research

**Windows Server Core 2019**

This is the operating system we installed in this lab and was the first time I used it. I did some more research on what it was and it's advantages over the GUI based Windows Server OS.

Because Windows Server Core only uses the command line it consumes significantly less resources. This also leads it to have a smaller attack surface for cyber attacks. In addition, Microsoft updates this OS less so fewer restarts are required.

The lack of a GUI is why a lot of these advantages exist but for some people no GUI is a big disadvantage.

Network Shell (Netsh) In this lab we ran a network shell to open the firewall on fs01 in order to manage the File Server. I did some more research into what a network shell is.

Netsh is a scripting utility for the command line that's used for display or modifying the network configuration of a computer. This utiltiy can be used to configure computers locally and remotely either via the command line or batch script.