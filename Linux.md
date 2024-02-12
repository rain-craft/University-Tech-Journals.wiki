[chmod](https://www.redhat.com/sysadmin/introduction-chmod)

[grep](https://www.man7.org/linux/man-pages/man1/grep.1.html)

## Working Notes



This week we added a Linux box to the network. We configured CentOS and set up a static IP address on it.

My first step was to configure the network card so that it was connected to the internal LAN. It was then time to set the IP address. There are two ways to set the IP address, via the command line or with an application called nmtui. I first tried to do this via the command line. I went to the directory /etc/sysconfig/network-scripts and edited the file ifcfg-ens192. I added an IP address, prefix, gateway, DNS1 and domain to this file and saved it. I then changed the hostname of the computer using the command `hostnamectl set-hostname dhcp01-rain`. Following that I created a new user account called rain-adm using the command `useradd rain-adm` I gave the account a password using the command `passwd rain-ad`m and then I added the account to the wheel group with the comamand `usermod -a -G wheel rain-adm`. Finally, I restarted the network.

Once the network had restarted I tested it by pinging google.com. When this didn't work I thought there may be a DNS error with name resolution so I tried pinging 8.8.8.8. This also didn't work. At this point I concluded I must have made an error in editing the ifcfg-ens192 so I reset the machine and decided to try setting the IP address using nmtui instead. Once the machine had been reset I booted it up and launched nmtui. I put in the IP address, gateway, DNS server, and search domain and changed the hostname. Then, I reset the network again and tried pinging google.com. But I got the same failure to ping as I had before. I did some digging and discovered that I had forgotten to turn on ad01 and fw01 after I had taken snapshots of them. Once I turned those on, I was able to ping google.com.

Next, I added an A and PTR record for dhcp01 to the DNS configuration on ad01. I tested that this was configured correctly by pinging dhcp01 from wks01. The ping was successful so I moved on to test if I could ssh into the Linux account. I used the command `ssh rain-adm@dhcp01-rain` and entered my password and had a successful ssh session.

Finally, I explored the history command and displayed the first 10 commands in my history file with the command `history | head -n 10`.

Bash history is used to store the last 500 commands on the system. There are two different ways to view your bash history on Linux. You can use history command or you can view the history file .bash_history. However, unlike the history command the history file does not write until you log off. So, when you view it, it will not have the history of your current session.

While bash history can be very useful it also comes with some security risks. Because it records all of the user commands, any command that involves the user entering their username and password is recorded. So, the users credentials end up being stored in a plain text file.

But there are some advantages to bash history. It can be helpful for remembering what commands you've done before. Or for viewing the activity that’s taken place on the computer.

To clear the bash history you can use the command` history -c`. This won’t immediately change the .bash_history file as that doesn’t update until you’ve logged off. If you want to immediately update the file to the now cleared history you can use the command `history-w` to overwrite the contents of the file with the current history, which would be blank.

## Linux Commands
### Grep

In my opinion this is one of the most powerful commands in Linux. Grep is a command used to search for strings, which doesn't sound that useful at first but there are so many instances where grep comes in handy. A big part of what makes grep so good is its use of regular expression. While you can do things like search for a whole word or letter, you can also do so much more.

**Syntax**

The primary syntax of grep is `grep search-term filename`. You can search more than one file, you just need to list every file you want to search.

Eg. `grep search-term file1 file2 file3`

To search all the files in a directory you replace the filename with `*` so that it becomes `grep search-term *` grep can also be used without the filename if you are using the `|` pipeline. In that instance grep is instead searching the output of the previous command.

The results of a grep search can be saved to a file with the command `grep search-term filename >> savefile.txt`

Arguements

Some of the most common arguments for grep are:

`-w` With this argument grep will only display results where the search term matches a whole word. Without this grep includes results where the search term is a sub string of another word.

`-i` In this arguement grep ignores the case when looking for a matching pattern. Without this option grep is case sensitive.

`-r` This argument tells grep to search recursively.It would be used with the * to search a directory but instead of stopping at that directory as it normally would grep will recursively search all sub directories.

`-v` This argument is used to have grep display only the lines that do not match the search pattern.

`-x` This argument is used to show only lines with an exact match. Lines that contain any other strings outside of the search pattern will not be displayed.

`-l` This argument is used to show the names of the files where a match has been found.

`-c` With this argument grep counts and displays the number of matches its found for the search

**Regular Expression**

There are a number of characters that can be used in grep to specify more detailed search parameters. When using regular expression you have to put the search term in quotes. These include:

`^` The carat symbol is placed in front of the string being searched and tells grep to only find matches that occur at the beginning of the line Eg. grep '^searchterm' file1

`$` The dollar symbol is placed at the end of the string being searched. It's used to find only lines that end with the search term. Eg. grep 'searchterm$' file1

You can use more than one character in your searches. A search using both ^ and $ would find lines that contained only the term being searched for.

`.` The period is used inside a string as a character that will match any character. For instance to search for a word that starts with "sea" and ends with "term" you would use the following command grep 'sea...term' file1

`[]` With brackets you can search for a group of characters that are contained in the brackets. For example to search for either "searchterm" or "searchteam" you would use the command grep 'searchte[ra]m' file1
### Alias

Another incredibly useful linux command, alias allows you to create aliases for commands in that shell session. You choose a word and instruct alias to execute a series of commands every time you use that word in that session.

The syntax of this command is `alias [aliasname] = 'commands'`.

For instance if you don't want to always type out the command clear you could use the following command to replace it in that session with the character 'c': `alias c = 'clear'`

If you wish to remove an alias you can use the command unalias. For example if you no longer want c to execute the clear command you could do the following : `unalias c`
### chmod

This command is used to change the permissions of a file. The basic permissions that you can modify are read, write, and execute.

Linux uses octal for its file permissions. Octal is a representation of the first 3 bits of binary. If you imagine a file with permission to read, write and execute as the binary 111, the read permission would be the left most bit (the most significant bit) and would have a value of 4, the write permission would be the bit in the middle and would have a value of 2, the execute permission would be the right most bit (the least significant bit) and would have a value of 1. So, full permissions for a file would consist of 4, 2, and 1 which adds up to 7.

For each file you can define the permissions for the user, the group, and others.

So to give yourself and your group full permissions for a file, and other users the ability to read and write to the file you would use the command: `chmod 776 filename` for the user and group this would correspond to the binary 111 or 7. For the others this would correspond to the binary 110 or 6.

Personally, I prefer to use numbers for the permissions but there is also the option to use symbolic representation. In symbolic representation you would use r for read, w for write, and x for execute and u for user, g for group, and o for others that you assign permissions to.

To give read, write, and execute permissions to the user and group and read and write permissions to others you would use the following command: `chmod ug+rwx o+rw filename`