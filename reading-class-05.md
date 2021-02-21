# What is an SMB Port + Ports 445 and 139 Explained
## What is it?
* SMB stands for Server Message Block Protocol
* It is a client-server communication protocol we use to share access to files, printers, serial ports, and network data
* It's a way for computers to talk to each other

## How does it work?
* Uses a client-server approach
* client makes request --> <-- Server responds
* This process is known as a **response-request protocol**
* After connection, it enables users or apps to request stuff from a file server and gain access to resources such as printer sharing, mail slots, and named pipes on the remote server. 
* This allows a user to open, read, move, create, and update files on the remote server. 

## Ports
* SMB uses TCP port 445
* Older port is 139, used by SMB dialects that communicate via NetBIOS, a transport layer protocol designed for use with Windows over a network.

## Always Improving
* SMB 1.0 is block-level vs streaming and was originally designed for small LANs.
* SMB 2.0 improved efficiency issues by dropping its hundreds of commands and subcommands down to just 19. 
* SMB 3.0 has added functionality and better performance, especially in virtualized data centers. Also important: big-time security enhancements like end to end encryption and a new Advanced Encryption Standard (AES) based signing algo.

## Dialects
* OG SMB goes back to the 1980s and there have been multiple dialects since then. 
* We use Samba in class, which is an open source implementation of the SMB protocol for Unix and Linux systems. 
* Currently we are on SMB 3.1.1, which has added support for advanced encryption, and other security improvements. 

## Security
* There are some known issues with exposing ports 139 and 445 to the Internet. 
* netstat command shows open ports
* An open port itself isn't necessarily dangerous and are needed to power communicate across the Internet. When is it dangerous then? When the service listening to the port is not configured correctly, left unpatched, vulnerable to exploits, or has poor network security rules. 
* Most dangerous open ports are **wormable** ports like what SMB uses, which are open by default in some operating systems. 
* This is how the WannaCry ransomware attack exploited early versions of the SMB protocol
* Wormable means an exploit can spread itself
* Windows has since released security updates to prevent this exploit

## Security Tips
* Avoid exposing SMB ports 135-139 and 445 publicly 
* ABP - Always be patching
* No single point of failure - back up the important things in a secured location
* Firewall and end point protection
* VPN - these encrypt and protect network traffic 
* VLANS can isolate internal network traffic
* MAC address filtering helps prevent unknown systems from accessing a network

Reference: https://www.upguard.com/blog/smb-port