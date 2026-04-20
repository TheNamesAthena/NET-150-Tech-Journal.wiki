# Entry for creating VLANs on a switch
* In this lab we configured VLANs on a network switch in Packet Tracer. We first used the Config tab and opened the VLAN Database. We then added three VLANs to each switch. VLAN 10 for ENG, VLAN 20 for MKT, and VLAN 30 for ACT. 

# Entry for configuring an interface as an Access port
* For configuring switch interfaces as access ports to assign individual PCs to their correct VLAN. I clicked on each FastEthernet interface in the Config tab and set the mode to Access, then specified the VLAN number that port belonged to.

# Entry for configuring an interface as a Trunk port
* GigabitEthernet interfaces as trunk ports to allowed traffic from multiple VLANs between switches. Unlike an access port, a trunk port carries traffic for all specified VLANs at once. I set the GigabitEthernet ports to Trunk mode and added VLANs 10, 20, and 30. For the 2nd floor switch we had to configure two trunk ports since it was the middle switch connecting both the 1st and 3rd floor switches.