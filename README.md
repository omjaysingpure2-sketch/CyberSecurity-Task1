\# Cyber Security Internship – Task 1



\## Scan Your Local Network for Open Ports



\### Objective

To scan my local network, identify active devices, find open ports, and understand the services running on those ports.



\### Tools Used

\- Nmap

\- Windows Command Prompt

\- Notepad



\### Network Information

\- Local IP Address: 192.168.0.100

\- Network Range: 192.168.0.0/24



\### Scan Command

```cmd

nmap -sS 192.168.0.0/24 -oN scan\_results.txt

```



\### Scan Results

The scan identified 3 active devices.



\*\*Device 1: 192.168.0.1 (TP-Link Router)\*\*

\- Port 22 – SSH

\- Port 53 – DNS

\- Port 80 – HTTP

\- Port 1900 – UPnP



\*\*Device 2: 192.168.0.101\*\*

\- Host was active.

\- No open ports were found among the 1000 default TCP ports scanned.



\*\*Device 3: 192.168.0.100 (My Laptop)\*\*

\- Port 135 – MSRPC

\- Port 139 – NetBIOS

\- Port 445 – Microsoft-DS (SMB)



\### Security Observations

\- Unnecessary open ports may increase security risks.

\- Router administration services should be properly secured.

\- Windows file-sharing services should be protected.

\- Keep devices updated and use a firewall.



\### Files Included

\- scan\_results.txt – Text scan report.

\- scan\_results.xml – XML scan report.

\- Screenshots – Folder containing screenshots of the process.



\### Conclusion

I successfully scanned my local network using Nmap, identified active devices and open ports, and learned about the services and possible security risks associated with them.

