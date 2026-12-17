DHCP (Dynamic Host Configuration Protocol)

    Introduction DHCP stands for Dynamic Host Configuration Protocol.

DHCP is a network management protocol used to automatically assign IP addresses and other network configuration information to devices connected to a network.

It eliminates the need to manually configure an IP address on every device.

For example, when you connect your laptop or mobile phone to Wi-Fi, the DHCP server automatically assigns an IP address to your device. 2. Definition DHCP is an application-layer protocol that automatically provides IP addresses, subnet masks, default gateways, and DNS server addresses to devices on a network. 3. Why Do We Need DHCP? DHCP is used because:

    It automatically assigns IP addresses.
    It reduces manual configuration.
    It prevents IP address conflicts.
    It makes network management easier.
    It saves time for network administrators.
    It allows devices to connect easily to a network.
    How Does DHCP Work? DHCP works through a four-step process known as DORA.

DORA stands for:

    D – Discover
    O – Offer
    R – Request
    A – Acknowledgement DHCP DORA Process DHCP Client DHCP Server | | |------ Discover ---------->| | | |<------- Offer ------------| | | |------- Request ---------->| | | |<------ Acknowledgement ---| | | | | IP Address Assigned Explanation of DORA

    DHCP Discover

The client broadcasts a message to find available DHCP servers on the network.

    DHCP Offer

The DHCP server responds by offering an available IP address to the client.

    DHCP Request

The client sends a request to accept the offered IP address.

    DHCP Acknowledgement (ACK)

The DHCP server confirms the assignment and provides the network configuration.

After this process, the device can communicate over the network. 5. Important Information Provided by DHCP DHCP provides the following information: Parameter Description IP Address Unique address assigned to a device Subnet Mask Identifies the network and host portions Default Gateway Address used to communicate outside the local network DNS Server Converts domain names into IP addresses Lease Time Duration for which an IP address is assigned 6. DHCP Ports DHCP uses UDP (User Datagram Protocol). Port Purpose UDP 67 DHCP Server UDP 68 DHCP Client Important: DHCP uses UDP rather than TCP. 7. Types of DHCP Allocation There are three main types of DHCP allocation.

    Dynamic Allocation

    IP addresses are assigned automatically.
    Addresses are assigned for a limited lease period.
    They can be reused by other devices.

    Automatic Allocation

    The DHCP server automatically assigns an available IP address.
    The address is generally assigned permanently to that client.

    Manual Allocation (Reservation)

    The administrator reserves a specific IP address for a particular device.
    The device receives the same reserved IP address whenever it connects.

    Advantages of DHCP
    Automatic IP address assignment.
    Reduces network administration work.
    Prevents duplicate IP addresses when properly configured.
    Easy network management.
    Efficient use of IP addresses.
    Supports devices joining and leaving networks.
    Disadvantages of DHCP
    If the DHCP server fails, new devices may not receive IP addresses.
    Incorrect DHCP configuration can cause network problems.
    Unauthorized DHCP servers can create security risks.
    DHCP requires proper network management.
    DHCP vs Static IP Address DHCP Static IP Automatically assigns IP addresses Manually configured Easy to manage Requires manual configuration IP addresses can change IP address generally remains fixed Suitable for client devices Useful for servers and network devices Uses a DHCP server Does not require DHCP
    Real-Life Example Suppose you connect your mobile phone to your home Wi-Fi.

The following process happens:

    Your mobile phone searches for a DHCP server.
    Your Wi-Fi router offers an available IP address.
    Your mobile phone requests that IP address.
    The router confirms the IP address.
    Your mobile phone can now communicate over the network. Example configuration: IP Address: 192.168.1.10 Subnet Mask: 255.255.255.0 Default Gateway: 192.168.1.1 DNS Server: 8.8.8.8
    Important DHCP Facts Feature Details Full Form Dynamic Host Configuration Protocol Protocol Layer Application Layer Transport Protocol UDP Server Port 67 Client Port 68 Communication Client-Server Main Process DORA Main Purpose Automatic IP Configuration Standard RFC 2131
    Conclusion DHCP (Dynamic Host Configuration Protocol) is an important networking protocol that automatically assigns IP addresses and other network configuration details to devices.

It simplifies network administration, reduces manual work, and helps devices communicate efficiently.

Remember for exams:

    DHCP = Dynamic Host Configuration Protocol.
    DHCP works at the Application Layer.
    DHCP uses UDP.
    Server Port = 67.
    Client Port = 68.
    DORA = Discover, Offer, Request, Acknowledgement.
