This week we joined a Linux box to our domain and configured it as an Apache server.
## Apache installation and configuration

I begin by setting up the new machine, connecting it to the internet, changing the hostname, creating a new user, and disabling root login over SSH.

Following that, I installed the httpd package with the command `yum install httpd` and added HTTP and HTTPS as defined services to my firewall with the commands `firewall-cmd --add-service=http --permanent` and `firewall-cmd --add-service=https --permanent`. Next I reloaded the firewall with the command `firewall-cmd --reload` so that those changes could take effect.

I then created a file called index.html in the directory /var/www/html with a message welcoming people to my page. After that, I installed php with the command `yum install -y php`. Next, I created a php script called index.php in the directory /var/www/html. My script welcome people to the page and told them what their hostname and IP address was.
## Joining the Domain

The first thing I did was install realmd and its dependencies using the command `sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`. Once that was installed I joined the domain with the command `realm join --user=rain-adm@zed.local rain.local` and entering the password for rain-adm when I was prompted to.