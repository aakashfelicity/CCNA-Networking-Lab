Static routing task 1

Scenario: Connecting Two Company Branches
A company has two office locations: Salem and Chennai. Each office has its own LAN, router and switch.

Employees in both offices need to communicate with each other to share business information. Currently, both office networks are isolated.

You are appointed as the network administrator. Configure the network to establish communication between the two offices using directly connected networks and static routing.
medium.com


Network requirements
Required devices:
- 2 Routers
- 2 Switches
- 4 PCs
IP addressing plan
Device	Interface	IP address
R1	G0/0	192.168.1.1/24
R1	G0/1	10.0.0.1/30
R2	G0/0	192.168.2.1/24
R2	G0/1	10.0.0.2/30
PC1	NIC	192.168.1.10/24
PC2	NIC	192.168.1.20/24
PC3	NIC	192.168.2.10/24
PC4	NIC	192.168.2.20/24
--------- requirements
1. Create the network topology using the required devices.
2. Connect PCs to switches.
3. Connect switches to their respective routers.
4. Establish a direct connection between R1 and R2.
5. Configure IP addresses on all router interfaces.
6. Configure the correct default gateway on all PCs.
7. Configure static routes on both routers.
8. Verify connectivity between both office networks.
9. Display the routing table on both routers.
Expected outcome
Test	Expected result
PC1 → PC2	Successful
PC3 → PC4	Successful
PC1 → PC3	Successful
PC2 → PC4	Successful
R1 → R2	Successful
Static route verification	Correct routes displayed

code used to connect a static connection between router 1 and 2

Router 1:
ip route 192.168.2.0 255.255.255.0 10.0.0.2
end

192.168.2.0 - destination ip 
255.255.255.0 - destination ip's subnet mask
10.0.0.2 - next hop

Router 2: 
192.168.1.10 255.255.255.0 10.0.0.1
end