Nmap (Network Mapper) is a powerful open-source tool for network discovery and security auditing. Here are some common Nmap command examples:
Basic Scans:
scan a single host.
Code

    nmap 192.168.1.1
Scan a hostname.
Code

    nmap example.com
Scan a range of IP addresses.
Code

    nmap 192.168.1.1-100
Scan an entire subnet (CIDR notation).
Code

    nmap 192.168.1.0/24
Scan multiple hosts.
Code

    nmap 192.168.1.1 192.168.1.5 example.com
Port Scanning:
Scan specific ports.
Code

    nmap -p 21,22,80,443 192.168.1.1
scan a range of ports.
Code

    nmap -p 1-1000 192.168.1.1
Scan all 65535 ports.
Code

    nmap -p- 192.168.1.1
Fast scan (scans fewer common ports).
Code

    nmap -F 192.168.1.1
Scan top N common ports.
Code

    nmap --top-ports 100 192.168.1.1
UDP Scan.
Code

    nmap -sU -p 53,161 192.168.1.1
Service and OS Detection:
Detect service versions on open ports.
Code

    nmap -sV 192.168.1.1
Detect operating system.
Code

    nmap -O 192.168.1.1
Aggressive scan (includes OS detection, version detection, script scanning, and traceroute):
Code

    nmap -A 192.168.1.1
Output Options:
Verbose output.
Code

    nmap -v 192.168.1.1
Save output to a normal text file:
Code

    nmap -oN output.txt 192.168.1.1
Save output to an XML file.
Code

    nmap -oX output.xml 192.168.1.1
Host Discovery:
Ping scan (only checks if hosts are up, no port scan):
Code

    nmap -sn 192.168.1.0/24
Treat all hosts as online (skip host discovery):
Code

    nmap -Pn 192.168.1.1