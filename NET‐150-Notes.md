# **Lab 1-1 1/19**

In this lab, I experimented with using the command prompt to ping other devices and examine the feedback from the pings.

tracert was pretty cool and useful in myopinion and it was interesting to watch the hops in real time.

I ran into no issues with the lab, and I enjoyed completing it. 

There was no lab specific extra questions on canvas for this lab. 

# **Lab 2-1 1/20**

In this lab, we used a software called "packet tracer" to build a simulated network and implement devices and cabling to our network.  

When using my VMs, I at first could not figure out how to get out of the windows 10 VM without restarting. Eventually I realized you need to press right control to exit your cursor out back onto your main computer. 

How do you deploy workstations and switches in Packet Tracer?
You click the section that holds that specific type of device or cable, and drag them onto the white board. 

How do connect these devices with cables?

You click on the lightning bolt, select the desired cable you want to use, then rightclick an item on the board to "plug in" the cord to the first device, and the same thing for the other, choosing which "port" it goes into. 

How do you access the command-line terminal on a Packet Tracer PC?
You goto the "PC0" window, click on "desktop" header, then click the command prompt icon. 

# **Lab 4-2 Intro to subnetting**

After completing 4-1, I had the required addresses, so it was pretty easy to fill out the starter file by adding the PCs and configuring them. As I configured the PCs I began to understand how default gateways, first, and last addresses work a bit better.

Because I did this lab late for half credit, I already had some of the knowledge to do this. I didn't run into any difficulties either, because I had all of the necessary info to complete it from lab 4-1. 

Using PDUs to see if the network is functioning properly was pretty cool to be able to do, and it is relatively straight forward. you click the envelope with the + sign, then click the device you want to send from, and then the one you want to recieve. from there, let it run once, then run it again since the first attempt almost always fails. 

# **Lab 5-1 Routing Lab**

In this lab, I configured a basic network with 3 different subnets, all connected to a main router. I followed ip traffic after running a few commands to understand more about how IP headers change as they traverse through the router. 

show ip route was useful to find the right destination for the packet. 

I did not run into any issues, and I also think I am starting to get a little more comfortable with subnetting. 

I connected to the router using copper straight-through cables connected from each respective PC to that subnet's switch, and from each switch to the router. Before doing any of that, I configured the router to have 3 active ethernet interfaces I could use to setup the network. 

# **Lab 7-1 Intro to Tracert**

In this lab, I learned how to use the tracert command on cmd prompt, and examine the results of the command on wireshark.

tracert (insert ip address here) was a useful command, and I think it will prove to be useful in future labs. 

I did not run into any issues or problems with the lab, it was relatively straight forward.

traceroute finds the path of routers between a source and destination IP by sending packets over and over, each one with an increasing the TTL of each packet by 1 with every new one sent. By doing this, the packets continue to keep hopping to the next IP address until it finds the requested destination, or runs out of hops to make. 

# **Lab 8-2 Static Routes**

In this lab, I set up 2 routers with several subnets, and then used static routing to allow the different PCs to be able to send packets to each other.

I ran into a lot of issues with packet tracer not saving my work properly, and I had to re-enter the gateway, ip, mask, etc for most of the devices several times. I then had issues getting the packets to send, because I had a few typos amongst the file that took me a while to find before I fixed it and got it working. 

to set up static routing on Edge Routers, you click on the router and then navigate to config. Then click "static" from the options on the left. You then type in the address and subnet mask, and next hop of the route you want, and hit "add". you can also manually type out the comman in the CLI terminal via enable, config terminal, and then "ip route" followed by the above information in order.


# **Lab 9-1 RIP Lab**

In this lab, I learned how to setup and use RIP v2 in the CLI terminal for each router, and then observe/analyze the PDU details for each rip trace packet. 

I did not run into any issues or problems, going through it and following along as we did it in class helped me understand what we were doing pretty well, and I was able to figure out all of the parts. 

To configuring RIPv2 on Packet Tracer, you type the following commands in order:
- enable
- config terminal 
- router rip
- version 2
- network <IP address(s) of networks directly connected to the router>
Include any troubleshooting steps you had to take

# **Lab 9-2 OSPF w/ Packet Tracer**

In this lab, I enabled and set up OSPF on 3 routers, and then examined the routes and the router's neighbors to analyze the directly connected routes. 


To configure OSPFv2 on Cisco: 
in the CLI terminal;
- enable
- config terminal
- router ospf 1
- network <network address> <mask> area <area #>

At first, I accidentally put the area as area 1 not 0, so I was recieving error messages constantly until I realized and fixed the command in the CLI terminal. 

# **Lab 10-1 Simple Routing Lab**

In this lab, I configured the IPs, masks, and default gateways for 3 pcs on a multilayer switch to allow each PC to ping eachother. 

I did not run into any issues or problems. 

To set the IP and subnet mask on different interfaces of a multilayer switch, I navigated to the config tab, and then clicked on each ethernet port that the PCs were connected to, and typed in the necessary information for each port.

To enter simulation mode in packet tracer, you click the "simulation" button in the bottom right of the packet tracer window. 

How do you set which types of packets you want to see in Simulation Mode?

To set which types of packets you want to see in Simulation Mode, you click "edit filters" in the bottom right in sim mode, then deselect every option except the types of packets you want to track. 

# **Lab 10-2 Observing ARP in packet tracer**

In this lab, I configured a switch with 4 PCs, assigning IP addresses and then pinging each one to find their MAC addresses in the switch's table. 

While using the show mac-address-table command, the table wasnt showing me all 4, instead only 2. I eventually figured out the issue, which was that I needed to ping all 4 pcs before running the command, otherwise they dont show up on the switch's table  

show mac-address-table in the CMD prompt on the switch shows its routing table

# **Lab 10-3 Simple Network in Packet Tracer**

Using simulation mode allows you to see the packets traverse between devices in real time, and inspect inbound/outbound packet details at each hop. 


To save your configuration on a router, go to the config tab, then click settings in the left side, then click “save nvram” button.

# **Lab 11-1 VLANs**

In this lab, I configured switches to support multiple VLANS, learned how to and setup trunk ports for the switches, and completed successful PDU pings once everything was successfully configured. 

for configuring an interface on an Access Port, you go to config, then click VLAN database, add the VLAN # and name, then add it. Then, for the ports you go to config, click the drop down menu that says vlan, and select the VLAN you want for that port.

For configuring an anterface on a Trunk Port, you click the access dropdown and click trunk, then from the vlan option drop down menu, select as many VLANs as you want for that port. 