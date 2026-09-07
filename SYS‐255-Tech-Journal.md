# **Lab 01 FW & Win Client 8/28**

In this lab, I setup and configured firewall / DNS settings to allow workstation and firewall devices to successfully ping champlain.edu, google.com, and use powershell to get personal information. I also used tracert to 

tracert was pretty cool and useful in my opinion and it was interesting to watch the hops in real time.

I ran into a LOT of issues in this lab. The issues were almost entirely because of the following:
1. I accidentally put a LAN for both network devices in hardware instead of putting the classes WAN for net0. 
2. Even with correct configuration, pings and other commands were unsuccessful more than 50% of the time, and I only got them to work after continuously spamming them until it was successful instead of comming back with unresolved host name or another error message. 

# **Lab 02 | DNS + ADDS Role 9/7**

Went into server manager, changed network config, aswell as device name to ad01-robinson
After restart, confirmed via cmd prompt that the name is changed and I can successfully ping google.com
Back in server manager, clicked "Manage" tab in the top right, then "add roles and features" and added 'Active Directory Domain Services'
To manage DNS, in server manager click 'DNS' on the left hand collumn, then right click the servername, then click the 'DNS Manager' option

