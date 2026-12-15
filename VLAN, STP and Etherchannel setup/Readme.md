As I continued learning CCNA concepts using Cisco Packet Tracer, I explored VLANs, Spanning Tree Protocol (STP), and EtherChannel. I practiced configuring these technologies on switches and observed how they work in a network environment.

1. VLAN (Virtual Local Area Network)

What I Learned:

Understood the concept of VLANs and how they logically divide a physical network into separate broadcast domains.
Learned how to create and configure VLANs on switches.
Assigned switch ports to specific VLANs.
Understood the difference between access ports and trunk ports.
Explored communication between devices within the same VLAN.

VLAN Configuration:

enable
configure terminal

vlan 10
name HR
exit

vlan 20
name IT
exit

interface  fa0/1
switchport mode access
switchport access vlan 10
exit

! Configure a trunk port
interface fa0/1
switchport mode trunk
exit

end

2. STP (Spanning Tree Protocol)

What I Learned:

Understood how STP prevents Layer 2 switching loops.
Learned about the Root Bridge election process.
Explored how switches select forwarding and blocking paths.
Understood the importance of redundant links in network design.
Observed STP behavior using Cisco Packet Tracer Simulation Mode.

STP Configuration:

enable
configure terminal

spanning-tree vlan 10 root primary			! Configure the switch as the Root Bridge for VLAN 10
spanning-tree vlan 20 root primary		! Configure the switch as the Root Bridge for VLAN 20

end

3. EtherChannel

What I Learned:

Understood the concept of EtherChannel.
Learned how multiple physical links can be combined into one logical link.
Explored how EtherChannel provides increased aggregate bandwidth and link redundancy.
Learned about different EtherChannel negotiation protocols, such as PAgP and LACP.
Practiced configuring EtherChannel between switches using LACP.

EtherChannel Configuration (LACP):

enable
configure terminal

! Select physical interfaces
interface range gigabitethernet 0/1-2

! Configure LACP
channel-group 1 mode active

exit

! Configure the logical port-channel interface
interface port-channel 1
switchport mode trunk

end


Tools Used
Cisco Packet Tracer
Cisco IOS CLI
Learning Outcomes

Through these hands-on labs, I gained practical knowledge of:

VLAN creation and configuration.
Inter-VLAN network segmentation concepts.
Trunk port configuration.
STP and loop prevention.
Root Bridge election.
EtherChannel configuration using LACP.
Switch-to-switch communication and redundancy.

I will continue exploring advanced networking concepts and documenting my practical CCNA learning journey.