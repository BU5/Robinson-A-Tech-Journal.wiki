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

# **Lab 7-1 Intro to Tracert**

In this lab, I learned how to use the tracert command on cmd prompt, and examine the results of the command on wireshark.

tracert (insert ip address here) was a useful command, and I think it will prove to be useful in future labs. 

I did not run into any issues or problems with the lab, it was relatively straight forward.

traceroute finds the path of routers between a source and destination IP by sending packets over and over, each one with an increasing the TTL of each packet by 1 with every new one sent. By doing this, the packets continue to keep hopping to the next IP address until it finds the requested destination, or runs out of hops to make. 

