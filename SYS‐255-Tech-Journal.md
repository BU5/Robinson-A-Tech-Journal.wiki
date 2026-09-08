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


