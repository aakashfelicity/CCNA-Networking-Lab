As part of my CCNA learning journey, I started exploring networking fundamentals using Cisco Packet Tracer.



I practiced creating different types of network topologies by connecting switches with end devices such as PCs and laptops.



What I Learned:

Understood the basic working principles of network switches.

Learned how to connect switches and end devices.

Practiced configuring IP addresses on PCs, laptops, and switches.

Learned how to configure a Switch Virtual Interface (SVI) for remote switch management.

Explored how data packets travel across a network.

Used Simulation Mode in Cisco Packet Tracer to observe and understand how messages travel between devices.

Learned how to configure and access switches remotely using Telnet and SSH.

Understood the difference between Telnet and SSH in terms of security.

Configuring an IP Address on a Switch



The following Cisco IOS commands were used to configure an IP address on VLAN 1 of a switch:



enable

configure terminal

interface vlan 1

ip address 192.168.10.10 255.255.255.0

no shutdown

exit



Configuring Telnet:



Telnet allows remote access to a switch through a command-line interface. However, it transmits data, including login credentials, without encryption.



enable

configure terminal



line vty 0 4

password cisco123

login

transport input telnet



end



Configuring SSH (Secure Shell):



SSH provides secure remote access to network devices by encrypting communication between the client and the switch.



enable

configure terminal



hostname Switch1

ip domain-name ccna.local



username admin password Admin@123



crypto key generate rsa

1024



ip ssh version 2



line vty 0 4

login local

transport input ssh



end



Command Explanation:



hostname Switch1 - Configures the switch hostname.

ip domain-name ccna.local - Configures the domain name required for RSA key generation.

username admin password Admin@123 - Creates a local administrative user.

crypto key generate rsa - Generates RSA keys for SSH.

ip ssh version 2 - Enables SSH version 2.

login local - Uses the locally configured username and password for authentication.

transport input ssh - Allows SSH connections on VTY lines.



Tools Used

Cisco Packet Tracer

Cisco IOS CLI

Learning Outcomes



Through these hands-on labs, I gained practical knowledge of:



Basic network topology creation.

Switch configuration and management.

IP address configuration.

Remote device management using Telnet and SSH.

Understanding secure and insecure remote access protocols.

Packet transmission and network communication using Simulation Mode.



This is the beginning of my CCNA learning journey. I will continue documenting my hands-on practice, configurations, and networking concepts as I progress.

