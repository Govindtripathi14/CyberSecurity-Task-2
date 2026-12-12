\# Cybersecurity Task 1: Local Network Port Scanning



\## Objective

To identify open TCP ports on a local computer using Nmap, understand the services running on those ports, and analyse potential network security risks.



\## Tools Used

\- Nmap 7.993

\- Windows PowerShell

\- Windows Firewall

\- Windows Command Prompt



\## Methodology

1\. Installed Nmap on Windows.

2\. Checked local network configuration using `ipconfig`.

3\. Used `netstat` to inspect listening connections.

4\. Performed a TCP SYN scan on localhost.

5\. Identified processes associated with open ports.

6\. Detected service versions using Nmap.

7\. Checked Windows Firewall status.

8\. Saved scan results as text files.



\## Commands Executed



```bash

nmap -sS 127.0.0.1

nmap -sS 127.0.0.1 -oN scan-results.txt

nmap -sV -p 135,445,1521,3306,5432 127.0.0.1 -oN service-details.txt

```



\## Scan Results



| Port | Service | Detected Version |

|---|---|---|

| 135 | Microsoft RPC | Windows RPC |

| 445 | Microsoft-DS | Not identified |

| 1521 | Oracle TNS Listener | 10.2.0.1.0 |

| 3306 | MySQL | 5.5.27 |

| 5432 | PostgreSQL | Not identified |



\## Process Identification



| Port | Process |

|---|---|

| 135 | svchost |

| 445 | System |

| 1521 | TNSLSNR |

| 3306 | mysqld |

| 5432 | postgres |



\## Security Risk Analysis



\- Port 135: Windows RPC services should be protected from untrusted access.

\- Port 445: File sharing services may expose systems to security threats if improperly configured.

\- Port 1521: Older Oracle versions may contain security vulnerabilities.

\- Port 3306: MySQL 5.5.27 is outdated and should be upgraded if still required.

\- Port 5432: PostgreSQL access should be restricted to trusted clients.



An open port does not automatically indicate a vulnerability. Further security testing is needed to confirm exposure.



\## Firewall Observation



Windows Firewall was enabled for Domain, Private, and Public profiles during the assessment.



\## Conclusion



Successfully performed a TCP SYN scan using Nmap and identified five open TCP ports on the local Windows computer. Identified the associated processes, detected available service versions, and documented potential security risks.



This exercise improved my understanding of port scanning, network reconnaissance, TCP services, and basic network security.



## Interview Questions and Answers

**1. What is an open port?**

An open port is a communication endpoint on a device that is accepting connections from applications or services. It allows network communication through a specific port number.

**2. How does Nmap perform a TCP SYN scan?**

Nmap sends a TCP SYN packet to the target port. If it receives a SYN-ACK response, the port is considered open. If it receives an RST response, the port is considered closed. This scanning technique is called a half-open scan because Nmap generally does not complete the TCP three-way handshake.

**3. What risks are associated with open ports?**

Open ports may expose services to unauthorized access, cyberattacks, data theft, and exploitation of software vulnerabilities, especially when services are outdated or poorly configured.

**4. Explain the difference between TCP and UDP scanning.**

- TCP scanning checks TCP ports using connection-oriented communication.
- UDP scanning checks UDP ports using connectionless communication.

TCP provides reliable, ordered data delivery, whereas UDP does not guarantee delivery or ordering.

**5. How can open ports be secured?**

- Close unnecessary ports.
- Disable unused services.
- Configure firewall rules.
- Keep software updated.
- Use strong authentication.
- Restrict access to trusted IP addresses.

**6. What is a firewall's role regarding ports?**

A firewall monitors incoming and outgoing network traffic and applies security rules to allow or block connections through specific ports. It helps prevent unauthorized network access.

**7. What is a port scan and why do attackers perform it?**

A port scan is a technique used to identify open, closed, and filtered ports on a device. Attackers may use it to discover running services and identify potential security weaknesses. Security professionals also use it for authorized security assessments.

**8. How does Wireshark complement port scanning?**

Nmap identifies open ports and services, while Wireshark captures and analyses network packets. Together, they help understand network communication and investigate how devices and services exchange data.


\## Repository Contents

\- `scan-results.txt` – Initial Nmap scan results.

\- `service-details.txt` – Service version detection results.

\- `README.md` – Project documentation.

