# Cyber-Security-Tools
Here is the summary of Information Gathering on Websites Using Linux.

This project focuses on the practical use of essential cybersecurity tools used for information gathering, network enumeration, and traffic analysis within Linux environments. The mini project is divided into four labs that provide hands-on experience with Nmap, MAC address spoofing, network monitoring, and packet analysis. These activities are crucial in ethical hacking, penetration testing, and digital forensics.

🧪 Lab 1 — Network Scanning Using Nmap

The first lab involves using Nmap, one of the most widely used tools for network reconnaissance. The task begins by identifying the IP address of a Windows target machine. Once the target IP is identified, several scans are performed to gather detailed information about the system.

Students use Nmap to enumerate:

✔️ OS Details

By running OS detection scans (-O), Nmap attempts to identify the target operating system along with version indicators. This provides insight into potential vulnerabilities associated with that OS.

✔️ Open Ports

Port scanning techniques (-sV, -sS, -Pn) reveal which network ports are open and accessible on the Windows machine. These ports are entry points that attackers may target.

✔️ Running Services

Service detection helps determine what software is active on each open port—such as HTTP, SMB, FTP, or RDP. Identifying service versions is crucial because outdated or misconfigured services may contain known vulnerabilities.

This lab teaches how network scanning is foundational in cybersecurity, helping analysts map attack surfaces before performing exploitation or security hardening.

🧪 Lab 2 — MAC Address Spoofing Using Macchanger

In Lab 2, the tool Macchanger is used to manipulate the MAC address of the Linux network interface. The MAC address is a hardware identifier assigned to network devices, but it can be modified (spoofed) for privacy, anonymity, or testing.

Students practice:

1. Checking the original MAC address

2. Assigning a completely random MAC address

3. Restoring the original hardware MAC

This exercise highlights how attackers may disguise their identity on a network, while defenders can use MAC spoofing during device testing or to bypass MAC-filtering restrictions.

🧪 Lab 3 — Network Enumeration Using Netstat

Lab 3 uses the Netstat utility to analyze network activity and routing information on a Windows machine.

Key tasks include:

✔️ Enumerating All Active Ports

Netstat displays all listening and established connections, helping identify ongoing sessions and potential unauthorized activity.

✔️ Displaying the Routing Table

Viewing routing entries reveals how traffic is directed within the system. This is vital in diagnosing misconfigurations, detecting malicious route injections, or understanding how packets flow across networks.

Netstat is a fundamental tool for analyzing live network behavior and spotting anomalies.

🧪 Lab 4 — Traffic Analysis Using Wireshark

The final lab introduces Wireshark, the industry-standard packet analyzer. Students capture live network traffic and inspect packets related to various protocols.

Using Wireshark, learners can:

1. Examine captured packets in detail

2. Identify communication between devices

3. Monitor protocols such as TCP, HTTP, DNS, ARP, and more

4. Understand how data flows across networks

Wireshark is essential for intrusion analysis, troubleshooting, and validating network security measures.

✅ Conclusion

Mini Project 3.0 provides practical experience across four critical areas of cybersecurity: network scanning, identity masking, system enumeration, and packet analysis. These foundational skills prepare students for advanced penetration testing, vulnerability assessment, and defensive security operations.
