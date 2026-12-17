1. Introduction to HTTP
HTTP (Hypertext Transfer Protocol) is an application-layer protocol used for communication between a web browser (client) and a web server.

It allows users to access websites, download files, submit forms, and exchange information over the internet.

Example: When you open a website such as Google, your browser sends an HTTP request to Google's server, and the server sends back an HTTP response.
How HTTP works
HTTP follows a client-server communication model.
medium.com


1. Client request: The browser sends a request to the web server.
2. Server processing: The server receives and processes the request.
3. Server response: The server sends the requested information.
4. Display: The browser displays the received webpage.
Important features of HTTP
- It is an application-layer protocol.
- It follows a client-server architecture.
- It is stateless, meaning each request is treated independently by default.
- It supports data transfer such as HTML, images, videos, and files.
- It commonly uses TCP for communication in HTTP/1.1 and HTTP/2.
- HTTP/3 uses QUIC over UDP.
Common HTTP methods
Method	Purpose
GET	Retrieve information from a server.
POST	Send data to a server.
PUT	Create or replace a resource.
DELETE	Delete a resource.
PATCH	Partially update a resource.
HEAD	Retrieve response headers without the response body.
HTTP status codes
Status codes indicate the result of an HTTP request.
Code	Meaning
200	OK – Request successful.
301	Moved Permanently.
400	Bad Request.
401	Unauthorized.
403	Forbidden.
404	Not Found.
500	Internal Server Error.
503	Service Unavailable.
2. HTTPS (Hypertext Transfer Protocol Secure)
HTTPS is the secure version of HTTP. It provides encrypted communication between a web browser and a web server using TLS (Transport Layer Security).

It protects sensitive information such as passwords, banking details, and personal information from being read or modified by unauthorized people during transmission.

Example: Online banking websites, payment gateways, and shopping websites use HTTPS to protect user information.
Important features of HTTPS
1. Encryption: Protects information by converting readable data into encrypted data.
2. Authentication: Verifies the identity of the server using a digital certificate.
3. Data integrity: Ensures that information is not modified during transmission.
4. Secure communication: Protects sensitive information from attackers.
3. Difference between HTTP and HTTPS
HTTP	HTTPS
Hypertext Transfer Protocol.	Hypertext Transfer Protocol Secure.
Not encrypted by default.	Communication is encrypted using TLS.
Less secure for sensitive data.	Provides protection for sensitive data.
Uses port 80 by default.	Uses port 443 by default.
Does not provide TLS-based server authentication.	Uses digital certificates for server authentication.
Data can be exposed during transmission.	Data is protected against eavesdropping and tampering.
URL starts with http://.	URL starts with https://.
Remember for exams:

HTTP provides communication, whereas HTTPS provides encrypted and authenticated communication.
4. SSL (Secure Sockets Layer)
SSL stands for Secure Sockets Layer. It is a security protocol developed by Netscape in the 1990s to provide secure communication between web browsers and web servers.

SSL was introduced to protect sensitive information, such as passwords, credit card details, and personal data, from unauthorized access.
Brief history of SSL
- 1994: SSL 1.0 was designed by Netscape but was never publicly released.
- 1995: SSL 2.0 was publicly released.
- 1996: SSL 3.0 was released with major security improvements.
- 1999: TLS 1.0 was introduced as the successor to SSL.
- 2015: SSL 2.0 and SSL 3.0 were deprecated because of security vulnerabilities.
Important: SSL is now outdated and insecure. Modern websites use TLS instead. 
DigiCert FAQ+1

5. TLS (Transport Layer Security)
TLS stands for Transport Layer Security. It is a cryptographic security protocol developed as the successor to SSL.

It provides secure communication between clients and servers over a network.

TLS provides three major security features:
1. Confidentiality: Encrypts information so unauthorized people cannot read it.
2. Authentication: Verifies the identity of the communicating server.
3. Integrity: Ensures that information is not modified during transmission.
Versions of TLS
Version	Release year	Status
TLS 1.0	1999	Deprecated
TLS 1.1	2006	Deprecated
TLS 1.2	2008	Widely supported
TLS 1.3	2018	Modern version
TLS 1.3 improves security and reduces the time required to establish a secure connection. 
TLS 1.3+1

6. Difference between SSL and TLS
SSL	TLS
Secure Sockets Layer.	Transport Layer Security.
Older security protocol.	Successor to SSL.
Developed by Netscape.	Standardized by the IETF.
Contains known security weaknesses.	Provides stronger modern security.
No longer considered secure.	Used for modern secure communication.
SSL 3.0 was its last version.	TLS 1.3 is a modern version.
Remember: SSL and TLS are related, but they are not the same protocol. TLS replaced SSL.
7. How SSL/TLS works (TLS Handshake)
The TLS handshake is the process through which a browser and a web server establish a secure connection before exchanging protected information.
secure.cisco.com


Steps involved in TLS handshake
Step 1: Client Hello

When a user visits an HTTPS website, the browser sends a ClientHello message to the server.

It contains:
- Supported TLS versions.
- Supported encryption algorithms.
- Random data.
- Key exchange information.
Step 2: Server Hello

The server responds with a ServerHello message.

It selects:
- The TLS version.
- The encryption algorithms.
- The key exchange parameters.
Step 3: Digital Certificate

The server sends its digital certificate to the browser.

The certificate contains information about the website's identity and its public key. It is issued or signed by a trusted Certificate Authority (CA).
The browser verifies the certificate to check whether it is valid and belongs to the requested website.

Step 4: Key Exchange

The browser and server establish shared secret key material using a key exchange mechanism, commonly ECDHE in a full TLS 1.3 handshake.

This allows both sides to independently derive the same session keys.

Step 5: Secure Connection Established

After successful authentication and handshake verification, both sides use the established session keys to encrypt and authenticate the data exchanged.

Step 6: Secure Data Transfer

Now the browser and server can exchange information securely, such as passwords, payment information, and webpage content.

These steps describe the basic full TLS 1.3 handshake. 
RFC Editor+1

Simple TLS working diagram
CLIENT (Web Browser)

Requests a secure connection

Client Hello

SERVER (Website)

Selects security parameters and sends certificate

Certificate verification and key exchange

SHARED SESSION KEYS

Both sides derive matching encryption keys

Secure encrypted communication


8. What is a Digital Certificate?
A Digital Certificate is an electronic document that verifies the identity of a website or server.

It is issued by a trusted Certificate Authority (CA).

It generally contains:
- Website domain name.
- Website's public key.
- Certificate Authority information.
- Validity period.
- Digital signature of the issuing authority.
Example: When you visit an HTTPS website, your browser checks its digital certificate to verify the server's identity.
9. What is a Certificate Authority (CA)?
A Certificate Authority is a trusted organization that issues and digitally signs certificates for websites.

Examples include:
- DigiCert
- Let's Encrypt
- GlobalSign
- Sectigo