# network-recon-lab
Network Reconnaissance Lab Using Nmap

Project Overview

In this lab, I performed basic network reconnaissance on my local network using Nmap. The goal was to identify active hosts, discover open ports, and understand the services exposed on network devices. This project helped me gain hands-on experience with one of the most widely used network scanning tools in cybersecurity.

Objectives

* Discover active devices on a local network.
* Perform TCP port scanning.
* Identify services running on open ports.
* Understand the security implications of exposed services.
* Practice documenting reconnaissance activities.

Tools Used

* Nmap
* Windows Command Prompt

Procedure

Identifying the Network Range

I used the ipconfig command to determine my local IPv4 address and subnet information. Based on this information, I identified the network range for scanning.

Host Discovery

I performed a host discovery scan to identify active devices connected to the network.

Example command:

nmap -sn 192.168.1.0/24

Port Scanning

After identifying active hosts, I conducted TCP SYN scans against selected devices to determine which ports were open.

Example command:

nmap -sS 

Service Enumeration

To gain additional information about discovered services, I used service version detection.

Example command:

nmap -sV 

Findings

The scan successfully identified active hosts on the local network and revealed several open ports associated with common network services.

Examples of commonly observed services include:

Port	Service
80	HTTP
443	HTTPS
22	SSH
445	SMB

The results demonstrated how different devices expose services depending on their role and configuration.

Security Analysis

During the analysis, I learned that open ports increase a device’s attack surface. While many open ports are necessary for normal operation, unnecessary services should be disabled whenever possible.

Key observations:

* Only required services should be exposed.
* Regular software updates are important.
* Remote access services should be protected using strong authentication.
* Network monitoring can help identify unexpected services.

Skills Demonstrated

* Network Reconnaissance
* Host Discovery
* Port Scanning
* Service Enumeration
* Security Analysis
* Technical Documentation

Lessons Learned

This project provided practical experience using Nmap and improved my understanding of network visibility and service exposure. I learned how to identify active devices, interpret scan results, and evaluate the security implications of open ports.

Disclaimer

All scanning activities were conducted on systems and networks for which authorization was granted.