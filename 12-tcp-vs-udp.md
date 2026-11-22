TCP vs UDP (Transmission Control Protocol vs User Datagram Protocol)
TCP and UDP are two important transport layer protocols in the TCP/IP model. They are used to transfer data between devices over a network.

The main difference is that TCP provides reliable data delivery, whereas UDP provides faster data transmission without guaranteeing delivery.
1. TCP (Transmission Control Protocol)
TCP is a connection-oriented protocol that provides reliable communication between two devices.

Before sending data, TCP establishes a connection between the sender and receiver.

Features of TCP:
1. Connection-oriented: Establishes a connection before data transmission.
2. Reliable: Ensures data reaches the destination.
3. Error checking: Detects errors during transmission.
4. Acknowledgment: Receiver confirms received data.
5. Retransmission: Lost packets are sent again.
6. Ordered delivery: Data is received in the correct sequence.
7. Flow control: Controls the speed of data transmission.
Examples of TCP:
- HTTP and HTTPS
- FTP (File Transfer Protocol)
- SMTP (Email)
- SSH (Secure Shell)
2. UDP (User Datagram Protocol)
UDP is a connectionless protocol that sends data without establishing a connection between the sender and receiver.

It is faster than TCP because it does not wait for acknowledgments or retransmit lost packets.

Features of UDP:
1. Connectionless: No connection establishment is required.
2. Faster: Provides fast data transmission.
3. Unreliable: Does not guarantee data delivery.
4. No acknowledgment: Does not confirm packet delivery.
5. No retransmission: Lost packets are generally not sent again.
6. No ordering: Packets may arrive in a different order.
7. Low overhead: Uses fewer resources.
Examples of UDP:
- Online gaming
- Live video streaming
- Video calls
- DNS (Domain Name System)
- VoIP (Voice over IP)
3. How TCP and UDP work



·····









TCP detects the lost third packet and retransmits it, so all five packets arrive.

Protocol
TCPUDP




Packet loss
No lossDrop packet 3










Give feedback

In TCP, if a packet is lost, the receiver can request it again, ensuring reliable delivery.

In UDP, if a packet is lost, the sender generally continues sending without retransmitting it.
4. Difference between TCP and UDP
Feature	TCP	UDP
Full form	Transmission Control Protocol	User Datagram Protocol
Connection	Connection-oriented	Connectionless
Speed	Slower	Faster
Reliability	Reliable	No delivery guarantee
Acknowledgment	Yes	No
Error checking	Yes	Yes
Retransmission	Yes	No
Data order	Maintains order	No ordering guarantee
Header size	20 bytes minimum	8 bytes
Flow control	Yes	No
Congestion control	Yes	No built-in congestion control
Communication	Stream-based	Datagram-based

5. Real-life examples










TCP – Downloading a file

Imagine downloading a PDF. Every part of the file must arrive correctly. TCP ensures missing data is retransmitted.













UDP – Online gaming

In online gaming, speed is important. Losing one small update is usually better than waiting for retransmission and experiencing lag.













UDP – Video calling

UDP helps deliver audio and video quickly. A small amount of missing data is generally preferable to noticeable delays.



6. Advantages and disadvantages
TCP	UDP
Reliable communication	High transmission speed
Ensures ordered delivery	Low overhead
Retransmits lost data	Suitable for real-time applications
More transmission overhead	No delivery guarantee
Can introduce latency	Packets can be lost or arrive out of order


  IMPORTANT POINTS 

- TCP and UDP operate at the Transport Layer.
- TCP is connection-oriented.
- UDP is connectionless.
- TCP uses acknowledgments and retransmission.
- UDP has a smaller header (8 bytes).
- TCP has a minimum header size of 20 bytes.
- Both TCP and UDP use port numbers for communication.
Conclusion: TCP is preferred when accuracy and reliability are important, such as file transfers and emails. UDP is preferred when speed and low latency are important, such as online gaming, video calls and live streaming.

- TCP = Reliability + Accuracy.
- UDP = Speed + Low Latency.