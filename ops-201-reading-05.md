## Reading Notes for Class 05, Self-Paced Ops 201

### Objective
The content covered in today's reading introduces us to the SMB protocol, the ports it uses, and some common commands for the command line that I'm sure will come in handy in the coming labs/ops challenges.

### Reading Comprehension (1)

Title = UpGuard: What is an SMB Port + Ports 445 and 139 Explained

* Server Message Block (SMB) Protocol is a client-server communication protocol used for sharing access to files, printers, serial ports, and data on a network. Essentially it's a way for computers to talk to each other.
* Since its inception in the 1980s, the SMB protocol has spawned multiple dialects designed to meet evolving network requirements. 
 
#### How Does the SMB Protocol Work?
* A client makes a specific request and the server responds accordingly - also know as a repsonse-request protocol. This protocol facilitates file shares between networked computers.
* Specifically, the SMB protocol enables users or applications to make requests to a file server and access resources on a remote server.
* SMB was originally created in the 80s by IBM and designed to run on top of NetBIOS over TCP using IP port 139. Software applications that run on a NetBios session service locate and identify each other via their NetBIOS names over TCP port 139.
* In 1996, Microsoft launched an initiative to rename SMB to Common Internet File System (CIFS), add more features, and attempted to have the protocol support direct connections over TCP port 445 <i>without </i>requiring NetBIOS as a transport. SMB still uses port 445 today.

#### What are Ports 139 and 445?
* SMB requires an open port on a computer or server to communicate with other systems. SMB ports are generally ports 139 and 445.
* Port 139 is used by SMB dialects that communicate over NetBIOS. It operates as an application layer network protocol for device communication in Windows operating systems over a network. Ex: printers communicate via Port 139.
* Port 445 is used by newer versions of SMB on top of a TCP stack, allowing SMB to communicate over the Internet. Meaning you can use IP addresses in order to use SMB.

#### Are Open Ports Dangerous?
* Open ports are necessary to communicate across the Internet. However, an open port can become a security risk when the service listening to the port is misconfigured, unpatched, vulnerable to exploits, or has poor network security rules.
* The most dangerous ports are wormable ports, like the one that the SMB protocol uses. 

#### How to Keep Ports 139 and 445 Secure
* Avoid exposing SMB ports
* Patch everything - Keep your systems up to date.
* No single point of failure - If your data is important, then it should be backed up to at least one other secure location.
* Use a firewall or endpoint protection - Blacklisting known attacker IPs and their most used ports
* Use a VPN - VPNs encrypt and protect network traffic.
* Implement VLANs - VLANs can be used to isolate internal network traffic.
* Use MAC address filtering - This can prevent unkown systems from accessing your network.

### Reading Comprehension (2)

(Video) Title = Professor Messer: Microsoft Command Line Tools

* Typing `help [command]` or `[command] /?` will prompt the command line to define the command and how to use it.
* `cls` = clear screen
* `dir` = list files and directories
* `cd` = change working directory
* `..` = the folder above the current folder
* `shutdown /s /t nn` = wait nn seconds, then shutdown
* `shutdown /r /t nn` = wait nn seconds, then shutdown and restart
* `shutdown /a` = abort the countdown!
* `dism` = deployment image servicing and management tool; manage windows imaging format files; make changes to your image via `dism`
* `sfc` = system file checker; scan integrity of all protected system files
* `diskpart` = managing storage devices
* `tasklist`= displays a list of currently running processes
* `taskkill /PID <pid> /f` = terminate tasks by process id (PID) or executable name
* `copy /v [filename] [destination]` = verifies that new files are written correctly
* `copy /y [filename] [destination]`= confirms you want to overwrite an existing destination file
* `xcopy` = copies files and directory trees

### Reading Comprehension (3)
Title = A+ Certification Cheat Sheet

* `ping <IP address>` = verify whether the other system is up and running by sending test messages to the IP specified
* `netstat` = can be used to see who is connected to your system, what ports are open, etc.; displays TCP/IP protocol statistics and connection information

### Things I'd like to know more about
* nada