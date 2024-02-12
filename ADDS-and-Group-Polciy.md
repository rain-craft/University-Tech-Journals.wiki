## Working Notes

This week we configured the ADDS by creating an Organizational Unit (OU) in our domain and enacting group policy.

I started by creating a parent OU called SYS255 and 3 child OU's called Accounts, Computers, and Groups. I then created 3 accounts, Alice, Bob, and Charlie in the Accounts OU and placed WKS01 in the Computers OU. In the group OU I created a new group called custom-desktop which I added users Alice and Bob to.

Following that, I went into the Group Policy Management and created a new Group Policy Object (GPO) called sys255-desktop. Once it was created, I modified its security filtering. I removed Authenticated Users and added Domain Computers and the custom-desktop group. Then in the Delegation tab I set "Apply group policy" to Deny.

Next, it was time to define what the policy did. I selected edit and in the Group Policy Management Editor I found the policy "Remove Recycle Bin icon from desktop" which I set to Enabled.

Finally, I verified that this policy was working by logging into WKS01 as Alice. I ran the command gpresult /r which displays the applied group policy objects. sys255-desktop was listed as an Applied Group Policy Object and there was no recycling bin on the desktop so I was able to conclude it had been successfully applied.

Now that I'd finished making a User Policy I worked on creating a Computer Policy. In the SYS255/Computers OU I created a new GPO called DisableLastLogin. I changed the Security Filter to apply to Domain Computers, and not Authenticated Users. Then I edited the GPO and set the policy "Do not display last user name" to enabled.

I verified this policy was being applied by logging into WKS01 as an Administrator and running the commands `gpupdate /force` which is used to force update group policies and `gpresult /scope computer /r` to show the applied group policy objects on that machine. DisableLastLogin was displayed under Applied Group Policy Objects. Finally, I logged out and looked at the log in screen. The previously logged in users were no longer show so I knew that the DisableLastLogin policy had taken effect.