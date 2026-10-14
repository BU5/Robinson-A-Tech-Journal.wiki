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

# **Securing SSH** assignment #
To secure SSH from remote root access:
* type 'sudo nano /etc/ssh/sshd_config' to edit the sshd_config file
* use the arrow keys to navigate down to the line that says 'PermitRootLogin' and change the field to 'no'
* write it to the file, and then exit 
* restart ssh by typing 'sudo systemctl restart sshd'

The difference between /var/log/btmp and journalctl -u sshd is that:
* /var/log/btmp records and logs all failed login attempts within a system, formatting it into binary
* journalctl -u sshd records all types of output for sshd in a readable file

# **Lab 04 | DHCP 9/21**

* From ad01, go into server manager, then click local server, then click 'IE Enhanced security config' 

<img width="1285" height="533" alt="image" src="https://github.com/user-attachments/assets/e4e5b63a-6ada-459a-9768-3afeeb447853" />
<img width="543" height="566" alt="image" src="https://github.com/user-attachments/assets/7da12f62-49b9-4325-b70b-4e1a16625915" />

install puTTY from explorer on the VM; 
<img width="617" height="566" alt="image" src="https://github.com/user-attachments/assets/4d7924dd-b474-4809-8967-46b35eaf5627" />

Open PuTTY, then type the host into the box and click 'open'
<img width="464" height="458" alt="image" src="https://github.com/user-attachments/assets/7e7ab0fc-796e-470b-b7b1-3571d9a626a2" />

* input the password for the ssh session
* type 'pwd && hostname && whoami' to confirm the ssh is correct and working
* install the DHCP server by using command 'sudo dnf install -y dhcp-server
* enter root with 'sudo -i'
* 'cp /etc/dhcpd.conf /etc/dhcp/dhcpd.conf.bak'
* then edit it by doing 'vi (or nano) /etc/dhcp/dhcpd.conf
* CAREFULLY type exactly as pictured below, and dont forget the } bracket at the end of the file
<img width="548" height="311" alt="image" src="https://github.com/user-attachments/assets/e4b0f4b1-1a87-4433-ba5f-5f46ab9e5bdf" />

* start dhcp with command 'systemctl start dhcpd' 
(the last D in dhcpD stands for Daemon, meaning service in linux talk)

* Enable dhcp to start on boot with 'systemctl enable dhcpd'
* from root, do the following commands;
<img width="408" height="61" alt="image" src="https://github.com/user-attachments/assets/f8348982-91c3-4b09-bc56-3b036b4fcffe" />

* Rerun 'firewall-cmd --list-all' and make sure it looks like this; 

<img width="449" height="272" alt="image" src="https://github.com/user-attachments/assets/bab24cc7-fc97-4c8f-b8ed-c5af16044334" />

* type 'exit' once to leave root, then 'exit' again to get out of PuTTY and end the SSH session

_**-----WIndows DHCP ------**_

* go into VM wks01-robinson.agresto and open Control Panel
* navigate according to the arrows:
<img width="814" height="295" alt="image" src="https://github.com/user-attachments/assets/8f4bbbd1-63a8-4403-89d0-31a5cfba7aec" />
* Click 'properties' 
<img width="369" height="457" alt="image" src="https://github.com/user-attachments/assets/c3419e0a-ea7b-462b-b528-0c7b2377d94d" />

* change the IPv4 properties to have the IP and DNS server addresses obtained automatically;
<img width="389" height="447" alt="image" src="https://github.com/user-attachments/assets/1d0ecf85-4adb-4755-a5de-e846260d9288" />

# **Lab 6 | Server Core & Remote Admin Tools 10/12**

Objective

Configure Windows Server Core (`FS01-ROBINSON`), establish centralized management via Server Manager and File Server Resource Manager (FSRM), setup folder sharing with NTFS/Share permissions, and deploy a Group Policy Object (GPO) to map the `S:` drive to `\\fs01-robinson\Sales` for members of the `Sales-Users` security group.

---
Step-by-Step Implementation & Deliverables

Deliverable 1: Initial Server Core Configuration (`sconfig`)
Configured network adapter settings, updated computer name, set update preferences, and joined the server to the Active Directory domain `robinson.local`.

* **Computer Name:** `FS01-ROBINSON`
* **Domain:** `robinson.local`
* **Static IP:** `10.0.5.8 /24`
* **Preferred DNS:** `10.0.5.6` (AD02)

Server Core sconfig Settings 
<img width="373" height="239" alt="image" src="https://github.com/user-attachments/assets/87710f45-6055-46e4-9a49-12b92d2a7bb3" />

Server Core Network Adapter Settings
<img width="374" height="250" alt="image" src="https://github.com/user-attachments/assets/99caacdf-fcf2-4a15-90aa-a81ca7617628" />


---
Deliverable 2: Remote Server Management Verification
Verified remote management capabilities by connecting to `FS01-ROBINSON` from the primary Domain Controller (`AD02-ROBINSON`) via Server Manager.

* Both `AD02-ROBINSON` (`10.0.5.6`) and `FS01-ROBINSON` (`10.0.5.8`) report **Online** manageability status in Server Manager.

Server Manager All Servers View
<img width="264" height="175" alt="image" src="https://github.com/user-attachments/assets/257ec2c0-b5eb-49b7-9667-a292d141159a" />

---
Deliverable 3: Remote FSRM & Share Provisioning
Configured File Server Resource Manager (FSRM) remotely from `ad-assessment` targeting `fs01-robinson.robinson.local` and provisioned the Sales share.

* **Local Share Path:** `C:\Shares\Sales`
* **Remote UNC Path:** `\\fs01-robinson\Sales`
* **Description:** *Sales to make those Cyber Dollars!*

File Server Resource Manager Console 
<img width="500" height="220" alt="image" src="https://github.com/user-attachments/assets/1c5fc704-6cdb-4733-a002-713e9350c642" />


---

Deliverable 4: Access Control & Permissions Testing
Configured NTFS and Share permissions on `\\fs01-robinson\Sales` to ensure only authorized sales personnel have access.

Steps Done:
1. Granted **Read/Write** access to user `Alice` (member of `Sales-Users`).
2. Denied/Restricted access to user `Bob` (non-member).
3. Executed command-line read/write verification on client workstation `WSK02`.

Verification Results:
* **Alice (Sales User):** Successfully created and read `hifromalice.txt` via command prompt.
* **Bob (Standard User):** Access denied when attempting to list or access `\\fs01-robinson\sales`.

*Alice Read/Write Verification:*
<img width="571" height="309" alt="image" src="https://github.com/user-attachments/assets/a2524bf8-81ec-4725-a1dd-7f02f48a8e5f" />


*Bob Access Denied:*
<img width="470" height="173" alt="image" src="https://github.com/user-attachments/assets/81af9fb2-0539-4cdf-ae90-8cd84dc0c361" />


---
Deliverable 5: Group Policy Mapped Drive Deployment
Created and linked a Group Policy Object (`S:\ drive map to \\fs01\sales`) to automatically map the `S:` drive to `\\fs01-robinson\Sales` for members of `Sales-Users` using Item-Level Targeting.

GPO Configuration:
* **GPO Name:** `S:\ drive map to \\fs01\sales`
* **Target Path:** `User Configuration -> Preferences -> Windows Settings -> Drive Maps`
* **Action:** Update
* **Location:** `\\fs01-robinson\Sales`
* **Item-Level Targeting:** `Security Group == DOMAIN\Sales-Users`

Verification & RSOP:
Ran `gpresult /r` on client workstation while logged in as `Alice`:
1. Confirmed GPO `S:\ drive map to \\fs01\sales` applied successfully under **Applied Group Policy Objects**.
2. Verified `Sales-Users` security group membership under **USER SETTINGS**.
3. Confirmed **sales share (S:)** appears in File Explorer under **This PC / Network locations**.

*Resultant Set of Policy (`gpresult /r`):*
<img width="574" height="683" alt="image" src="https://github.com/user-attachments/assets/7d3c142a-415a-4ff9-84fa-4f45bb8f5e36" />


*Mapped Drive File Explorer View:*

<img width="562" height="369" alt="image" src="https://github.com/user-attachments/assets/28525f93-18be-4e2f-97a1-835c69c0260a" />

---------
Troubleshooting Notes
* **Time Synchronization:** Ensured all domain controllers, member servers, and workstations were synced to the same time source to prevent Kerberos authentication failures.
* **Drive Mapping Scope:** Utilizing Item-Level Targeting via Group Policy Preferences prevents logon script overhead while ensuring non-sales users do not receive unnecessary drive allocations.

-------------- 
Here is an **"Extended Analysis & Deep Dive"** section designed to append directly to the end of your GitHub tech journal. It dives deeper into the concepts underlying your lab—specifically addressing security best practices, Active Directory mechanics, and enterprise-scale considerations.

---
Labs Topics Explored Further

Group Policy Preferences (GPP) vs. Legacy Logon Scripts
While legacy environments frequently relied on PowerShell or Batch scripts (`net use S: \\fs01-robinson\Sales`) executed via GPO Logon Scripts, **Group Policy Preferences (GPP)** provides significant advantages:
* **Item-Level Targeting (ILT):** Evaluates targeted attributes (e.g., AD Group membership, IP ranges, OS version) client-side without launching external script engines, reducing logon latency.
* **State Enforcement:** By utilizing the **Update** or **Replace** actions, GPP enforces drive consistency on every background policy refresh (default: every 90 minutes with a random 30-minute offset), automatically restoring broken or manually disconnected drives.
* **Maintainability:** Eliminates the maintenance overhead and risk of hardcoded scripts in `SYSVOL`.

File Server Resource Manager (FSRM) & Security Best Practices
FSRM provides centralized administrative oversight for Windows file infrastructures:
* **Quota Management:** Prevents single departments from consuming entire storage volumes by applying soft or hard storage limits on `C:\Shares\Sales`.
* **File Screening & Ransomware Defense:** FSRM can be configured to block specific extensions (e.g., `.crypto`, `.locky`, or executable files like `.exe` and `.bat`) from being written to network shares, serving as an effective automated layer against malicious encryption activity.

Permission Architecture: Access-Based Enumeration (ABE)
To complement Item-Level Targeting, enterprise file shares should combine **NTFS Permissions** and **Share Permissions** with **Access-Based Enumeration (ABE)**:
* **How ABE Works:** When enabled on `\\fs01-robinson\Sales`, Windows hides files and subfolders from users who do not have explicit **Read** permissions.
* **Security Benefit:** Even if a non-sales user manually browses the share path, ABE ensures they cannot see the underlying folder hierarchy, reducing network reconnaissance risks and user confusion.

# **Apache Lab | 10/14**

## Domain Joining on Linux

1. Enter root so 'sudo' isn't needed each command
sudo -i (enter password)

2. Install the required packages
```dnf install -y realmd sssd adcli oddjob oddjob-mkhomedir samba-common-tools krb5-workstation```

realm join will fail if underlying client tools aren't installed. Packages such as sssd, adcli, oddjob, and oddjob-mkhomedir must be installed prior to attempting to domain join.

3. Discover the domain and verify its reachability
```realm discover robinson.local```

4. Join the domain using a domain admin privileged account and credentials
```realm join --user=robinson.agresto-adm robinson.local```
(enter password for adm user)

5. Permit domain account access

```realm permit --all```

To confirm that you have successfully joined a domain, run;

```realm list```

this will output all of the realms the user account is a member of.

### Apache Installation & firewall-cmd config

2. Install the Apache web server package
```dnf install -y httpd```

3. Enable the service on boot and start immediately
```systemctl enable --now httpd```

4. Permanently open HTTP and HTTPS services / Ports in the firewall 
```firewall-cmd --permanent --add-service=http --add-service=https``` OR
```firewall-cmd --permanent --add-port=80/tcp --add-port=443/tcp```

5. Reload firewall configuration to apply the made changes
firewall-cmd --reload

6. Check your active firewall rules to make sure services are operating and/or ports are open
```firewall-cmd --list-all``` OR
```firewall-cmd --list-ports```