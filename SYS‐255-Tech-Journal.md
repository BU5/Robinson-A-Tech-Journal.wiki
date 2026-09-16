# **Lab 01 FW & Win Client 8/28**

In this lab, I setup and configured firewall / DNS settings to allow workstation and firewall devices to successfully ping champlain.edu, google.com, and use powershell to get personal information. I also used tracert to 

tracert was pretty cool and useful in my opinion and it was interesting to watch the hops in real time.

I ran into a LOT of issues in this lab. The issues were almost entirely because of the following:
1. I accidentally put a LAN for both network devices in hardware instead of putting the classes WAN for net0. 
2. Even with correct configuration, pings and other commands were unsuccessful more than 50% of the time, and I only got them to work after continuously spamming them until it was successful instead of comming back with unresolved host name or another error message. 

# **Lab 02 | DNS + ADDS Role 9/7**

Went into server manager of ad01 vm, changed network config to: 
IP Address:  10.0.5.5
Netmask: 255.255.255.0
Gateway 10.0.5.2 
DNS 10.0.5.2
aswell as device name to ad01-robinson

After restart, confirmed via cmd prompt that the name is changed and that I have external connectivity by checking forsuccessful ping ofgoogle.com 

Back in server manager, clicked "Manage" tab in the top right, then "add roles and features" --> 'Active Directory Domain Services' --> add features --> click the 'restart destination server' option and confirm 'yes'

Click the blue hyperlink 'promote this server to a domain controller' (confirm that hostname has been set before doing so)

In AD DS config wizard --> Deployment Config, choose 'add new forest' and named the root domain name robinson.local

(note - domain admin = power over everything within an AD domain, local admin = power ovr everything within an installed OS but not within AD)

To manage DNS, in server manager click 'DNS' on the left hand collumn, then right click the servername, then click the 'DNS Manager' option
from inside DNS manager, drop down 'forward lookup zones' then robinson.local, then right click. select 'new host'
name the host fw01-robinson and check the box that says Update associated PTR record

Add reverse DNS by right click on reverse lookup zones and clicking 'new zone'. set the network id to 10.0.5

Made a new PTR record by unchecking the 'update PTR record' box, applying changes, then rechecking the box and applying changes again. Refresh it for it to appear, it didnt show up until I did.

To make domain users, select 'AD DS' from the left hand collumn in Server Manager, then click 'Active Directory Users and Computers'
click robinson.local to drop down the options, then right click 'Users' folder, --> new --> User
Added an admin privileged account (robinson.agresto-adm) and a non priviledged account (robinson.agresto)
Added the admin perms account to the 'Domain Admins' group by right clicking the user --> 'Add to a group' then typing 'Domain Admins' into the field. Click 'Check Names' to the right of the text field to make sure the group is valid and recognised, and goes where you want. 

changed DNS of wks01 to 10.0.5.5 (address of ad01)

joined wks01 to robinson.local domain by going into Control Panel --> system and security --> system --> system properties, then clicking the 'change' box. Select 'Domain' instead of workgroup, then typed in 'robinson.local' the name of my domain. 

Entered robinson.agresto-adm credentials, and successfully joined wks01 to the domain.

# **Lab 03 | Linux 9/14**

**Network**
* Create a backup of the VM dhcp01 before beginning
* Change the network adapter to my own personal LAN (sys255-02-lan-robinson.agresto)
* when greeted with 'localhost login:', enter champuser as username, Ch@mpl@1n!26 as password
* use the command 'sudo nmtui' and then use the arrow keys to navigate within the window
* configured 'wired connection 1' to the following network specifications: IP Address to 10.0.5.3, netmask /24, Gateway to 10.0.5.2, DNS to 10.0.5.5, Search domains to robinson.local
* use arrow keys to exit out of connection editing, and into 'set system hostname', then set hostname to dhcp01-robinson

**Privileged User** 
* use command 'sudo adduser rob' to add a new named user
* use command 'sudo passwd rob', and then enter + retype the password you want to use
* use command 'sudo usermod -aG wheel rob' to add my newly named user to the wheel group (admin privs in linux)
* check if it worked by using 'groups' command 

**DNS**
* go into ad01 VM and open the server manager --> DNS tab on left hand collumn --> right click the server --> click 'DNS manager' option
* click down the forward lookup zones folder and right-click on robinson.local --> new host (A or AAAA) option 
* set the name to dhcp01-robinson and IP to 10.0.5.3, and check the box to make a PTR record --> add host button when done

**SSH**
* used command 'hostname' to show current host name
* used command ssh rob@dhcp01-robinson and entered password 
* successfully started an ssh session

# **Securing SSH**
To secure SSH from remote root access:
* type 'sudo nano /etc/ssh/sshd_config' to edit the sshd_config file
* use the arrow keys to navigate down to the line that says 'PermitRootLogin' and change the field to 'no'
* write it to the file, and then exit 
* restart ssh by typing 'sudo systemctl restart sshd'

The difference between /var/log/btmp and journalctl -u sshd is that:
* /var/log/btmp records and logs all failed login attempts within a system, formatting it into binary
* journalctl -u sshd records all types of output for sshd in a readable file