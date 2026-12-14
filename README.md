
Group 3
Member :
Yorn Thanon (Leader)
Rey kongkea (kon team)
Meng Sangha ( Ring kon team)
MONY SOVANNCHOUT 
Norn Phearum
Packet Tracer - Who Hears the Broadcast?
Objectives
Part 1: Observe Broadcast Traffic in a VLAN Implementation
Part 2: Complete Review Questions
Scenario
In this activity, a 24-port Catalyst 2960 switch is fully populated. All ports are in use. You will observe broadcast traffic in a VLAN implementation and answer some reflection questions.
Instructions
Step 1: Use ping to generate traffic.
Click PC0 and click the Desktop tab > Command Prompt.
Enter the ping 192.168.1.8 command. The ping should succeed.
Unlike a LAN, a VLAN is a broadcast domain created by switches. Using Packet Tracer Simulation mode, ping the end devices within their own VLAN. Based on your observation, answer the questions in Step 2.
Step 2: Generate and examine broadcast traffic in a VLAN implementation.
Switch to Simulation mode.
Click Edit Filters in the Simulation Panel. Uncheck the Show All/None checkbox. Check the ICMP checkbox.
Click the Add Complex PDU tool, this is the open envelope icon on the right toolbar.
Float the mouse cursor over the topology and the pointer changes to an envelope with a plus (+) sign.
Click PC0 to serve as the source for this test message and the Create Complex PDU dialog window opens. Enter the following values:
Destination IP Address: 255.255.255.255 (broadcast address)
Sequence Number: 1
One Shot Time: 0
Within the PDU settings, the default for Select Application: is PING.
What are at least 3 other applications available for use?
HTTP, FTP, Telnet (also SMTP, DNS, TFTP).
Click Create PDU. This test broadcast packet now appears in the Simulation Panel Event List. It also appears in the PDU List window. It is the first PDU for Scenario 0.
Click Capture/Forward twice.
What happened to the packet?
The switch flooded the broadcast out every port in the same VLAN as the sender. Only PCs in that VLAN received it; PCs in other VLANs did not.
Repeat this process for PC8 and PC16.
Reflection Questions
1. If a PC in VLAN 10 sends a broadcast message, which devices receive it?
All other PCs in VLAN 10 (PC8 - PC15).
2. If a PC in VLAN 20 sends a broadcast message, which devices receive it?
All other PCs in VLAN 20 (PC16 - PC23).
3. If a PC in VLAN 30 sends a broadcast message, which devices receive it?
All other PCs in VLAN 30 (PC0 - PC7).
4. What happens to a frame sent from a PC in VLAN 10 to a PC in VLAN 30?
The switch does not forward it to the other VLAN, so the frame is dropped. A router (inter-VLAN routing) is required for the two VLANs to communicate.
5. Which ports on the switch light up if a PC connected to port 11 sends a unicast message to a PC connected to port 13?
Only ports 11 and 13, because both are in VLAN 10 and the switch forwards the unicast frame directly to the destination port.
6. Which ports on the switch light if a PC connected to port 2 sends a unicast message to a PC connected to port 23?
Only port 2 (the sender). Port 2 is in VLAN 30 and port 23 is in VLAN 20, so the switch does not forward the frame.
7. In terms of ports, what are the collision domains on the switch?
There are 24 collision domains: each switch port is its own collision domain.
8. In terms of ports, what are the broadcast domains on the switch?
There are 3 broadcast domains, one per VLAN:
VLAN 30: ports 1 - 8
VLAN 10: ports 9 - 16
VLAN 20: ports 17 - 24
Answer
Step1

Step2
a.
b.
What are at least 3 other applications available for use?
HTTP, FTP, Telnet (also SMTP, DNS, TFTP).
What happened to the packet?
The switch flooded the broadcast out every port in the same VLAN as the sender. Only PCs in that VLAN received it; PCs in other VLANs did not.

Packet Tracer - Investigate a VLAN Implementation
Packet Tracer - Investigate a VLAN Implementation.pdf

Part 1: Observe Broadcast Traffic in a VLAN Implementation
step1.


Step2.


Part 2: Observe Broadcast Traffic without VLANs
Step1.
What command is used to delete the startup configuration of the switches?
erase startup-config (or write erase)
Where is the VLAN file stored in the switches?
In flash memory, in the file vlan.dat.
What command deletes the VLAN file stored in the switches?
delete flash:vlan.dat

Packet Tracer - VLAN Configuration.pdf


step3

Reflection Questions (3.2.8)
If a PC in VLAN 10 sends a broadcast message, which devices receive it?
All other PCs in VLAN 10 (PC1, PC4, PC7).
If a PC in VLAN 20 sends a broadcast message, which devices receive it?
All other PCs in VLAN 20 (PC2, PC5, PC8).
If a PC in VLAN 30 sends a broadcast message, which devices receive it?
All other PCs in VLAN 30 (PC3, PC6, PC9).
What happens to a frame sent from a PC in VLAN 10 to a PC in VLAN 30?
The switch does not forward it to the other VLAN, so the frame is dropped. A router (inter-VLAN routing) is required for the VLANs to communicate.
In terms of ports, what are the collision domains on the switch?
Each switch port is its own collision domain.
In terms of ports, what are the broadcast domains on the switch?
There are 3 broadcast domains, one per VLAN (VLAN 10, 20 and 30). After the VLAN configuration is deleted in Part 2, there is only 1 broadcast domain.
Packet Tracer - VLAN Configuration
Packet Tracer - VLAN Configuration.pdf
Answer
Part 1: View the Default VLAN Configuration
Step1.

Step2.



What benefits can VLANs provide to the network?
VLANs provide smaller broadcast domains, which improves network performance. They improve security by separating groups of users. They reduce cost because fewer switches and routers are needed. They also make management easier, because users can be moved, added, or changed logically without rewiring.
Part 2: Configure VLANs
Step 1: Create and name VLANs on S1.


Step 2: Verify the VLAN configuration.
Which command will only display the VLAN name, status, and associated ports on a switch?
show vlan brief
Step 3: Create the VLANs on S2 and S3.


Step 4: Verify the VLAN configuration.

Part 3: Assign VLANs to Ports
Step 1: Assign VLANs to the active ports on S2. a. Configure the interfaces as access ports and assign the VLANs as follows:


b. Assign the remaining ports to the appropriate VLAN.

Step 2: Assign VLANs to the active ports on S3. S3 uses the same VLAN access port assignments as S2. Configure the interfaces as access ports and assign the VLANs as follows:

Step 3: Assign the VOICE VLAN to FastEthernet 0/11 on S3.

Step 4: Verify loss of connectivity. Previously, PCs that shared the same network could ping each other successfully. Study the output of from the following command on S2 and answer the following questions based on your knowledge of communication between VLANS. Pay close attention to the Gig0/1 port assignment.

Try pinging between PC1 and PC4.


Packet Tracer - Configure Trunks 
Addressing Table 
Device 
Interface 
IP Address 
Subnet Mask 
Switch Port 
VLAN
PC1 
NIC 
172.17.10.21 
255.255.255.0 
S2 F0/11 
10
PC2 
NIC 
172.17.20.22 
255.255.255.0 
S2 F0/18 
20
PC3 
NIC 
172.17.30.23 
255.255.255.0 
S2 F0/6 
30
PC4 
NIC 
172.17.10.24 
255.255.255.0 
S3 F0/11 
10
PC5 
NIC 
172.17.20.25 
255.255.255.0 
S3 F0/18 
20
PC6 Blank Line - no additional information
NIC 
172.17.30.26 
255.255.255.0 
S3 F0/6 
30 



Objectives 
Part 1: Verify VLANs 
Part 2: Configure Trunks 
Background 
Trunks are required to pass VLAN information between switches. A port on a switch is either an access port  or a trunk port. Access ports carry traffic from a specific VLAN assigned to the port. A trunk port by default is a  member of all VLANs. Therefore, it carries traffic for all VLANs. This activity focuses on creating trunk ports  and assigning them to a native VLAN other than the default. 
Instructions 
Part 1: Verify VLANs 
Step 1: Display the current VLANs. 
Open configuration window 
a. On S1, issue the command that will display all VLANs configured. There should be ten VLANs in total.  Notice that all 26 access ports on the switch are assigned to VLAN 1. 

b. On S2 and S3, display and verify that all the VLANs are configured and assigned to the correct switch  ports according to the Addressing Table. 


Close configuration window 
Step 2: Verify loss of connectivity between PCs on the same network. 
Ping between hosts on the same VLAN on the different switches. Although PC1 and PC4 are on the same  network, they cannot ping one another. This is because the ports connecting the switches are assigned to  VLAN 1 by default. In order to provide connectivity between the PCs on the same network and VLAN, trunks  must be configured. 



Part 2: Configure Trunks 
Step 1: Configure trunking on S1 and use VLAN 99 as the native VLAN. 
Open configuration window
 2013 - 2022 Cisco and/or its affiliates. All rights reserved. Cisco Public Page 1 of 2 www.netacad.com 
Packet Tracer - Configure Trunks 
a. Configure G0/1 and G0/2 interfaces on S1 for trunking. 
S1(config)# interface range g0/1 - 2 
S1(config-if)# switchport mode trunk 

b. Configure VLAN 99 as the native VLAN for G0/1 and G0/2 interfaces on S1. 
S1(config-if)# switchport trunk native vlan 99 

The trunk port takes about a short time to become active due to Spanning Tree Protocol. Click Fast  Forward Time to speed the process. After the ports become active, you will periodically receive the  following syslog messages: 
%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet0/2  (99), with S3 GigabitEthernet0/2 (1). 
%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet0/1  (99), with S2 GigabitEthernet0/1 (1). 
You configured VLAN 99 as the native VLAN on S1. However, S2 and S3 are using VLAN 1 as the  default native VLAN as indicated by the syslog message. 
Question: 
Although you have a native VLAN mismatch, pings between PCs on the same VLAN are now successful.  Explain. 
The native VLAN only affects untagged frames. Traffic from VLANs 10, 20 and 30 is tagged with 802.1Q on the trunk, so it is delivered to the correct VLAN on the other switch even though the native VLANs do not match. Only untagged traffic (such as CDP or VLAN 1/99 traffic) would be affected by the mismatch.
Type your answers here. 
Step 2: Verify trunking is enabled on S2 and S3. 
On S2 and S3, issue the show interface trunk command to confirm that DTP has successfully negotiated  trunking with S1 on S2 and S3. The output also displays information about the trunk interfaces on S2 and S3. You will learn more about DTP later in the course. 


Question: 
Which active VLANs are allowed to cross the trunk? 
VLANs 1, 10, 20, 30, 99 (and the other VLANs configured on the switch). By default a trunk allows all VLANs (1-1005), and the output of show interface trunk lists the active VLANs under "Vlans allowed and active in management domain".
Type your answers here. 
Step 3: Correct the native VLAN mismatch on S2 and S3. 
a. Configure VLAN 99 as the native VLAN for the appropriate interfaces on 
S2 and S3. b. Issue show interface trunk command to verify the correct native VLAN configuration. 


Step 4: Verify configurations on S2 and S3. 
a. Issue the show interface interface switchport command to verify that the native VLAN is now 99. 
b. Use the show vlan command to display information regarding configured VLANs. Question: 

Why is port G0/1 on S2 no longer assigned to VLAN 1? 
Because G0/1 is now a trunk port. A trunk port is not assigned to a single VLAN, so show vlan does not list it under VLAN 1 (or any access VLAN). It carries traffic for all VLANs using 802.1Q tagging.
Type your answers here. 
Close configuration window 
End of document
 2013 - 2022 Cisco and/or its affiliates. All rights reserved. Cisco Public Page 2 of 2 www.netacad.com 


Lab - Configure VLANs and Trunking
Lab - Configure VLANs and Trunking
Objectives 
Part 1: Build the Network and Configure Basic Device Settings 
Part 2: Create VLANs and Assign Switch Ports 
Part 3: Maintain VLAN Port Assignments and the VLAN Database 
Part 4: Configure an 802.1Q Trunk between the Switches 
Part 5: Delete the VLAN Database 

Background / Scenario 
Modern switches use virtual local-area networks (VLANs) to improve network performance by separating  large Layer 2 broadcast domains into smaller ones. VLANs can also be used as a security measure by  controlling which hosts can communicate. In general, VLANs make it easier to design a network to support  the goals of an organization. 
VLAN trunks are used to span VLANs across multiple devices. Trunks allow the traffic from multiple VLANS to  travel over a single link, while keeping the VLAN identification and segmentation intact. 
In this lab, you will create VLANs on both switches in the topology, assign VLANs to switch access ports,  verify that VLANs are working as expected, and then create a VLAN trunk between the two switches to allow  hosts in the same VLAN to communicate through the trunk, regardless of which switch the host is actually  attached to. 
Note: The switches used with CCNA hands-on labs are Cisco Catalyst 2960s with Cisco IOS Release 15.2(2)  (lanbasek9 image). Other routers, switches, and Cisco IOS versions can be used. Depending on the model and Cisco IOS version, the commands available and the output produced might vary from what is shown in  the labs. Refer to the Router Interface Summary Table at the end of the lab for the correct interface identifiers. 
Note: Ensure that the routers and switches have been erased and have no startup configurations. If you are  unsure contact your instructor.
Instructions 
Part 1: Build the Network and Configure Basic Device Settings In Part 1, you will set up the network topology and configure basic settings on the PC hosts and switches. 
Step 1: Cable the network as shown in the topology. 
Attach the devices as shown in the topology diagram, and cable as necessary. 

Step 2: Configure basic settings for each switch. 
a. Console into the switch and enable privileged EXEC mode. 
Open configuration window 
b. Enter configuration mode. 
c. Assign a device name to the switch. 
d. Disable DNS lookup to prevent the router from attempting to translate incorrectly entered commands as  though they were host names. 
e. Assign class as the privileged EXEC encrypted password. 
f. Assign cisco as the console password and enable login. 
g. Assign cisco as the vty password and enable login. 
h. Encrypt the plaintext passwords. 
i. Create a banner that warns anyone accessing the device that unauthorized access is prohibited. j. Configure the IP address listed in the Addressing Table for VLAN 1 on the switch. k. Shut down all interfaces that will not be used. 
l. Set the clock on the switch. 
m. Save the running configuration to the startup configuration file. 




Step 3: Configure PC hosts. 
Refer to the Addressing Table for PC host address information. 




Step 4: Test connectivity. 
Verify that the PC hosts can ping one another. 
Note: It may be necessary to disable the PCs firewall to ping between PCs. 
Questions: 
Can PC-A ping PC-B? 
Type your answers here. 
Can PC-A ping S1? 
Type your answers here.


Lab - Configure VLANs and Trunking 
Can PC-B ping S2? 
Type your answers here. 
Open configuration window 
Can S1 ping S2? 
Type your answers here. 

If you answered no to any of the above questions, why were the pings unsuccessful? 
The pings failed because the PCs are in a different subnet (192.168.10.0/24) than the switches' management IP addresses (192.168.1.0/24). There is no router or Layer 3 device to route traffic between the two networks.
Part 2: Create VLANs and Assign Switch Ports 
In Part 2, you will create Management, Operations, Parking_Lot, and Native VLANs on both switches. You will  then assign the VLANs to the appropriate interface. The show vlan command is used to verify your  configuration settings. 
Step 1: Create VLANs on the switches. 
Open configuration window 
a. Create the VLANs on S1. 
S1(config)# vlan 10 
S1(config-vlan)# name Operations 
S1(config-vlan)# vlan 20 
S1(config-vlan)# name Parking_Lot 
S1(config-vlan)# vlan 99 
S1(config-vlan)# name Management 
S1(config-vlan)# vlan 1000 
S1(config-vlan)# name Native 
S1(config-vlan)# end 

b. Create the same VLANs on S2. 

c. Issue the show vlan brief command to view the list of VLANs on S1. 
S1# show vlan brief 
VLAN Name Status Ports 
---- -------------------------------- --------- ------------------------------- 1 default active Fa0/1, Fa0/2, Fa0/3, Fa0/4  Fa0/5, Fa0/6, Fa0/7, Fa0/8  Fa0/9, Fa0/10, Fa0/11, Fa0/12  Fa0/13, Fa0/14, Fa0/15, Fa0/16 Fa0/17, Fa0/18, Fa0/19, Fa0/20 
 Fa0/21, Fa0/22, Fa0/23, Fa0/24  Gi0/1, Gi0/2 
10 Operations active 
20 Parking_Lot active 
99 Management active 
1000 Native active 
1002 fddi-default act/unsup 
1003 token-ring-default act/unsup 
1004 fddinet-default act/unsup

Lab - Configure VLANs and Trunking 
1005 trnet-default act/unsup 
Questions: 
What is the default VLAN? 
VLAN 1 (name: default)
Type your answers here. 
What ports are assigned to the default VLAN? 
All switch ports: Fa0/1 to Fa0/24 and Gi0/1 to Gi0/2
Type your answers here. 
Step 2: Assign VLANs to the correct switch interfaces. 
a. Assign VLANs to the interfaces on S1. 
1) Assign PC-A to the Operation VLAN. 
S1(config)# interface f0/6 
S1(config-if)# switchport mode access 
S1(config-if)# switchport access vlan 10 
2) Move the switch IP address VLAN 99. 
S1(config)# interface vlan 1 
S1(config-if)# no ip address 
S1(config-if)# interface vlan 99 
S1(config-if)# ip address 192.168.1.11 255.255.255.0 
S1(config-if)# end 

b. Issue the show vlan brief command and verify that the VLANs are assigned to the correct interfaces. 

c. Issue the show ip interface brief command. 
S1# show ip interface brief
Question: 
What is the status of VLAN 99? Explain. 
VLAN 99 is down/down. No active port is assigned to VLAN 99 yet (F0/6 is in VLAN 10, and F0/1 is in VLAN 1), so the VLAN 99 interface stays down.

Type your answers here. 
d. Assign PC-B to the Operations VLAN on S2. 

e. Remove the IP address for VLAN 1 on S2. 
f. Configure an IP address for VLAN 99 on S2 according to the Addressing Table. 
g. Use the show vlan brief command to verify that the VLANs are assigned to the correct interfaces. 
Questions: 
Is S1 able to ping S2? Explain. 
No. S1 and S2 now have their IP addresses in VLAN 99, but the link between them (F0/1) is an access port in VLAN 1, so VLAN 99 traffic cannot pass. No trunk exists yet.


Type your answers here. 
Close configuration window 
Is PC-A able to ping PC-B? Explain. 
No. PC-A is in VLAN 10 on S1 and PC-B is in VLAN 10 on S2, but the F0/1 link only carries VLAN 1 (it is not a trunk), so VLAN 10 traffic cannot cross between the switches.
Step 3: Remove a VLAN ID from the VLAN database. 
a. Add VLAN 30 to interface F0/24 without issuing the global VLAN command. 
S1(config)# interface f0/24 
S1(config-if)# switchport access vlan 30 
% Access VLAN does not exist. Creating vlan 30 

Note: Current switch technology no longer requires that the vlan command be issued to add a VLAN to  the database. By assigning an unknown VLAN to a port, the VLAN will be created and added to the VLAN  database. 
b. Verify that the new VLAN is displayed in the VLAN table. 
Question: 
What is the default name of VLAN 30? 
VLAN0030
Type your ans
Type your answers here. 
c. Use the no vlan 30 command to remove VLAN 30 from the VLAN database. 
S1(config)# no vlan 30 
S1(config)# end 


d. Issue the show vlan brief command. F0/24 was assigned to VLAN 30. 

Question: 
After deleting VLAN 30 from the VLAN database, what VLAN is port F0/24 assigned to? What happens to  the traffic destined to the host attached to F0/24? 

F0/24 is still assigned to VLAN 30, but VLAN 30 no longer exists, so the port is inactive. It does not appear in the show vlan brief output.

Type your answers here. 
e. Issue the no switchport access vlan command on interface F0/24. 

f. Issue the show vlan brief command to determine the VLAN assignment for F0/24. Questions: 
To which VLAN is F0/24 assigned? 
VLAN 1 (default)
Type your answers h
Lab - Configure VLANs and Trunking 
Note: Before removing a VLAN from the database, it is recommended that you reassign all the ports  assigned to that VLAN. 
Why should you reassign a port to another VLAN before removing the VLAN from the VLAN database? 
If a VLAN is deleted while a port is still assigned to it, the port becomes inactive and stops forwarding traffic. The host attached to that port loses connectivity until the port is reassigned to a valid VLAN. Reassigning the port first keeps it active.

Part 4: Configure an 802.1Q Trunk Between the Switches 
In Part 4, you will configure interface F0/1 to use the Dynamic Trunking Protocol (DTP) to allow it to negotiate  the trunk mode. After this has been accomplished and verified, you will disable DTP on interface F0/1 and  manually configure it as a trunk. 
Step 1: Use DTP to initiate trunking on F0/1. 
The default DTP mode of a 2960 switch port is dynamic auto. This allows the interface to convert the link to a  trunk if the neighboring interface is set to trunk or dynamic desirable mode. 
Open configuration window 
a. Set F0/1 on S1 to negotiate trunk mode. 
S1(config)# interface f0/1 
S1(config-if)# switchport mode dynamic desirable 
Sep 19 02:51:47.257: %LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1,  changed state to up 
Sep 19 02:51:47.291: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan99, changed  state to up 

You should also receive link status messages on S2. 
S2# 
Sep 19 02:42:19.424: %LINK-3-UPDOWN: Interface FastEthernet0/1, changed state to up Sep 19 02:42:21.454: %LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan99, changed  state to up 
Sep 19 02:42:22.419: %LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1,  changed state to up 

b. Issue the show vlan brief command on S1 and S2. Interface F0/1 is no longer assigned to VLAN 1.  Trunked interfaces are not listed in the VLAN table. 



c. Issue the show interfaces trunk command to view trunked interfaces. Notice that the mode on S1 is set  to desirable, and the mode on S2 is set to auto. 
S1# show interfaces trunk 

S2# show interfaces trunk 

Note: By default, all VLANs are allowed on a trunk. The switchport trunk command allows you to control  what VLANs have access to the trunk. For this lab, keep the default settings which allows all VLANs to  traverse F0/1. 
Close configuration window 
d. Verify that VLAN traffic is traveling over trunk interface F0/1. 
Questions: 
Can S1 ping S2? 
Yes. Both switches have their management IP on VLAN 99, and the trunk on F0/1 now carries VLAN 99 between them.

Type your answers here. 
Can PC-A ping PC-B? 
Yes. Both PCs are in VLAN 10 and the same subnet (192.168.10.0/24), and the trunk carries VLAN 10 between the switches.


Type your answers here.
♥ 2013 - 2019 Cisco and/or its affiliates. All rights reserved. Cisco Public Page 6 of 8 www.netacad.com 
Lab - Configure VLANs and Trunking 
Can PC-A ping S1? 
No. PC-A is in VLAN 10 (192.168.10.0/24) and S1 is in VLAN 99 (192.168.1.0/24). They are in different VLANs and subnets, and there is no router or Layer 3 device to route between them.


Type your answers here. 
Can PC-B ping S2? 
No. Same reason: PC-B is in VLAN 10 and S2 is in VLAN 99, with no Layer 3 device to route between them.
Type your answers here. 



Type your answers here.




