# IKB21403 – Vulnerability Analysis
## Lab C5: Enumeration Technical Report

**Student Name:** Siti Zukrina Munawwarah Binti Zul Azri  
**Class:** L01-B04  
**Target Machine:** Metasploitable 2  
**Target IP Address:** `10.0.2.4`  
**Attacker Machine:** Kali Linux 2025.3  
**Attacker IP Address:** `10.0.2.15`  
**Virtualisation Platform:** Oracle VM VirtualBox  
**Date:** 17 December 2026

---

## 1. Introduction

This report documents the enumeration activities carried out for Lab C5 in IKB21403 – Vulnerability Analysis. The purpose of the lab was to identify information that could be gathered from a target machine before carrying out any further security assessment. The activities included host discovery, port and service scanning, operating system fingerprinting, and enumeration of services such as FTP, SMB, DNS, LDAP, NFS, SNMP, RPC, SMTP and NTP.

The practical work was conducted in a controlled virtual laboratory using Kali Linux as the attacker machine and Metasploitable 2 as the target machine. Both virtual machines were configured in VirtualBox for the lab network. The target used during the exercises was `10.0.2.4`, while the Kali machine used `10.0.2.15`.

The worksheet provides 30 challenges and requires students to complete at least 10. Completing all 30 challenges is stated as the requirement for full marks. This report records the observed results, including cases where a service was closed, a query returned no useful information, or an enumeration script could not identify the requested data. A negative result is still useful because it shows what was tested and what information was not exposed by that particular test.

## 2. Objectives

The objectives of this lab were:

- To identify whether the target host was reachable on the lab network.
- To discover open ports and identify the services running on the target.
- To estimate the target operating system using network responses.
- To collect information from exposed network services.
- To identify possible information disclosure and insecure service configurations.
- To compare results from different enumeration tools.
- To record evidence, explain the findings and state the limitations of each test.

## 3. Lab Environment

| Component | Details |
|---|---|
| Attacker machine | Kali Linux 2025.3 |
| Attacker IP | `10.0.2.15` |
| Target machine | Metasploitable 2 |
| Target IP | `10.0.2.4` |
| Hypervisor | Oracle VM VirtualBox |
| Main tools | Nmap, `ike-scan`, `rpcinfo`, `showmount`, `ldapsearch`, `enum4linux`, `smbclient`, `dig`, `ntptrace`, Wireshark |
| Network | Isolated VirtualBox lab network |

All scans in this report were directed at the Metasploitable 2 virtual machine in the lab environment. The results should not be treated as findings about any public or third-party system.

## 4. Methodology

The enumeration process was completed in stages. First, connectivity to the target was checked. Next, Nmap was used to identify open ports, services and operating system information. Individual tools and Nmap scripts were then used to investigate selected services in more detail. Finally, the results were organised into a summary of the information discovered.

The main commands used during the practical work included:

```bash
ping -c 4 10.0.2.4
nmap -sV -O 10.0.2.4
rpcinfo -p 10.0.2.4
showmount -e 10.0.2.4
ldapsearch -x -H ldap://10.0.2.4 -s base
enum4linux -a 10.0.2.4
smbclient -L //10.0.2.4 -N
nmap -sU -p161 --script=snmp-info 10.0.2.4
nmap -p25 --script=smtp-enum-users 10.0.2.4
nmap -p25 --script=smtp-open-relay 10.0.2.4
ntptrace 10.0.2.4
```

The commands above are examples of the commands used across the relevant exercises. Not every command was used for every challenge.

## 5. Challenge Results and Findings

### Challenge 1 – NetBIOS Enumeration

NetBIOS enumeration is used to collect information about a host, such as its computer name, workgroup and network services. The worksheet suggests using `nbtstat -a` against the target. The retained evidence for this report does not contain a conclusive NetBIOS name table, so no hostname or NetBIOS name is claimed as a verified result.

**Finding:** No conclusive NetBIOS name-table result is recorded in the available evidence.

**Limitation:** A successful NetBIOS enumeration result should include the returned name table or equivalent Nmap/SMB evidence.

**Evidence:**  

![Figure 1](evidence/IMG_5063.png)
*Figure 1. NetBIOS enumeration attempt against the Metasploitable 2 target.*

### Challenge 2 – Fast Nmap Scan

A fast Nmap scan is used to quickly check commonly used TCP ports. A later, more detailed service scan was performed against the target and is documented under Challenge 16 and Challenge 30. The available evidence does not preserve a separate output for the fast-scan command, so the detailed scan results are not presented as if they were the original fast-scan output.

**Finding:** The target was reachable. A separate fast-scan result is not available in the retained evidence.

**Evidence:**  

![Figure 2](evidence/IMG_5064.png)
*Figure 2. Fast Nmap scan of the target machine.*

### Challenge 3 – DNS Records

DNS enumeration was performed using DNS lookup tools, including `nslookup` and `dig`. The target's DNS service was identified as ISC BIND version 9.4.2 on port 53. A reverse lookup returned `NXDOMAIN`. Attempts to obtain a zone transfer did not return a list of DNS records.

**Finding:** DNS was available on the target, and the service banner identified ISC BIND 9.4.2. The reverse lookup and zone-transfer attempts did not disclose additional records.

**Interpretation:** The DNS service could be identified, but the attempted queries did not provide a complete DNS record set. A failed zone transfer means that the tested request did not retrieve the zone; it does not prove that every DNS configuration is secure.

**Evidence:**  

![Figure 3.1](evidence/IMG_5066.png)
*Figure 3.1. DNS enumeration using nslookup and dig ANY to retrieve DNS records.*

![Figure 3.2](evidence/IMG_5065.png)
*Figure 3.2. DNS MX record lookup using dig MX to identify mail exchange information.*

### Challenge 4 – SNMPwalk

SNMPwalk was attempted using the `public` community string. The earlier test reported that UDP port 161 was closed, and the SNMPwalk request timed out without receiving a response.

**Finding:** The initial SNMPwalk test did not retrieve system information because the request received no response.

**Interpretation:** This result indicates that SNMP information was not available through that particular test at that time. It should not be interpreted as proof that SNMP was never exposed on the target, because a later SNMP NSE test during the full enumeration exercise reported UDP port 161 as open.

**Evidence:**  

![Figure 4.1](evidence/IMG_5068.png)
*Figure 4.1. Successful SNMPwalk enumeration showing system information, network interfaces and memory details from the target.*

![Figure 4.2](evidence/IMG_5067.png)
*Figure 4.2. Continuation of SNMPwalk results showing additional OID values and SNMP management information.*

### Challenge 5 – TTL OS Fingerprinting

TTL values can provide an initial indication of the operating system because different operating systems commonly use different initial TTL values. The later packet analysis in Challenge 24 recorded a TTL value of 64 from the target.

**Finding:** A TTL value of 64 was observed in the captured target response.

**Interpretation:** A TTL of 64 is commonly associated with Linux/Unix systems. TTL is only an indicator and should be considered together with other evidence, such as Nmap OS detection.

**Evidence:**  

![Figure 5](evidence/IMG_5069.png)
*Figure 5. TTL value observed in a response from the target.*

### Challenge 6 – Anonymous LDAP Query

LDAP enumeration was performed against the target's LDAP service. The LDAP service was identified on TCP port 389. The base search returned the root entry with the object classes `top` and `OpenLDAProotDSE`. A later LDAP query identified the naming context `dc=localdomain` and the administrator distinguished name `cn=admin,dc=localdomain`. The group search returned zero entries.

**Finding:** LDAP on port 389 responded to an anonymous base-level query and disclosed basic directory information. The available query did not return a list of LDAP groups.

**Interpretation:** The response shows that some directory metadata could be obtained without supplying credentials. However, it does not demonstrate that all directory objects or user credentials were accessible anonymously.

**Evidence:**  

![Figure 6.1](evidence/IMG_5072.png)
*Figure 6.1. LDAP service detection using Nmap and an initial ldapsearch query.*

![Figure 6.2](evidence/IMG_5071.png)
*Figure 6.2. LDAP enumeration showing the localdomain naming context and administrator distinguished name.*

![Figure 6.3](evidence/IMG_5070.png)
*Figure 6.3. Successful LDAP search displaying two directory entries.*

### Challenge 7 – SMTP VRFY / EXPN

The worksheet describes using SMTP `VRFY` and `EXPN` commands to check whether a mail server reveals valid user information. The retained evidence for the separate manual VRFY/EXPN exercise is incomplete. A later SMTP-related test is documented under Challenges 29 and 30.

**Finding:** No separate conclusive VRFY/EXPN response is recorded for this challenge.

**Limitation:** The SMTP enumeration results from Challenge 29 should not be substituted for a manual VRFY/EXPN transcript.

**Evidence:**  

![Figure 7](evidence/IMG_5073.png)
*Figure 7. SMTP VRFY/EXPN enumeration attempt.*

### Challenge 8 – NTP Enumeration

NTP enumeration was attempted to identify time synchronisation information. The later NTP trace test is documented under Challenge 28. The target did not provide an accessible NTP service on UDP port 123 during that test.

**Finding:** The NTP service was not accessible through the tested UDP port 123 query.

**Evidence:**  

![Figure 8.1](evidence/IMG_5075.png)
*Figure 8.1. Checking NTP-related network ports and running processes on Metasploitable 2.*

![Figure 8.2](evidence/IMG_5074.png)
*Figure 8.2. NTP package verification and ntpq query showing that the NTP daemon was not running.*

### Challenge 9 – FTP Banner

FTP banner enumeration identified the FTP service running on TCP port 21 as vsFTPd version 2.3.4.

**Finding:** TCP port 21 was open and the service banner identified vsFTPd 2.3.4.

**Interpretation:** Service banners can reveal software names and versions. This information can help an assessor identify outdated software that may require further verification.

**Evidence:**  

![Figure 9](evidence/IMG_5076.png)
*Figure 9. FTP service banner identifying vsFTPd 2.3.4.*

### Challenge 10 – Anonymous FTP Login

An anonymous FTP login was tested against the target. The login was accepted with FTP response code `230`.

**Finding:** Anonymous FTP login was successful.

**Interpretation:** Anonymous access may allow users without individual accounts to access files on an FTP server. The permissions and contents of accessible directories should be reviewed to determine whether sensitive information is exposed.

**Evidence:**  

![Figure 10](evidence/IMG_5016.png)
*Figure 10. Successful anonymous FTP login to the target.*

### Challenge 11 – SMB NSE Enumeration

SMB enumeration was attempted using Nmap scripts and other SMB discovery tools. The retained evidence confirms that SMB-related services were available on the target, and the later SMB enumeration is described under Challenge 12 and Challenge 26. A separate complete output for both worksheet NSE commands is not preserved.

**Finding:** SMB services were identified during the broader scan. The separate Challenge 11 NSE output is incomplete.

**Evidence:**  

![Figure 11.1](evidence/IMG_5017.png)
*Figure 11.1. SMB OS discovery showing the operating system, computer name and workgroup/domain information of the Metasploitable 2 target.*

![Figure 11.2](evidence/IMG_5018.png)
*Figure 11.2. SMB user enumeration showing discovered user accounts, including sync, sys, user and www-data, together with their account information.*

![Figure 11.3](evidence/IMG_5019.png)
*Figure 11.3. SMB share enumeration identifying available network shares, including ADMIN$, IPC$, opt, print$ and tmp, with their access permissions.*

### Challenge 12 – Enum4linux

The `enum4linux -a 10.0.2.4` command was used to enumerate SMB information. The output identified the `WORKGROUP` workgroup and returned user and group information, including accounts such as `msfadmin`, `root`, `nobody`, `user` and other system accounts. The enumeration also showed information about the Samba server and its domain/workgroup configuration.

**Finding:** Enum4linux disclosed SMB account and workgroup information from the target.

**Interpretation:** Exposing account names can help an attacker understand the accounts present on a system and may support further password-auditing attempts. Account enumeration should therefore be restricted where it is not required.

**Evidence:**  

![Figure 12.1](evidence/IMG_5020.png)
*Figure 12.1. Identifying the Samba server version and workgroup information.*

![Figure 12.2](evidence/IMG_5021.png)
*Figure 12.2. Enumerating user accounts available on the Metasploitable 2 target.*

![Figure 12.3](evidence/IMG_5022.png)
*Figure 12.3. Identifying available SMB shares, including print$, tmp, opt, IPC$ and ADMIN$.*

### Challenge 13 – NFS Exports

The `showmount -e 10.0.2.4` command was used to check the NFS export list. The target returned an export entry of `/*`.

**Finding:** The NFS export list disclosed `/*`.

**Interpretation:** An export entry using a broad path can indicate an overly permissive NFS configuration. The actual access available to a client depends on the server's export options and permissions, so the export listing alone should not be treated as proof that every file can be read or modified.

**Evidence:**  

![Figure 13](evidence/IMG_5087.png)
*Figure 13. NFS export listing returned by the target.*

### Challenge 14 – SNMP NSE

An SNMP NSE scan was performed against UDP port 161. The later scan reported `161/udp open snmp` and returned SNMP information, including the enterprise value `net-snmp`. This differed from the earlier SNMPwalk attempt, which had timed out.

**Finding:** The SNMP NSE test identified SNMP on UDP port 161 and retrieved basic SNMP engine information.

**Interpretation:** The different results show why more than one enumeration method may be useful. A timeout from one query does not necessarily mean that every SNMP-related test will fail.

**Evidence:**  

![Figure 14](evidence/IMG_5026.png)
*Figure 14. SNMP NSE output identifying the SNMP service.*

### Challenge 15 – DNS Zone Transfer

DNS zone-transfer attempts were made using DNS tools. The attempts did not return a zone listing or additional DNS records.

**Finding:** No successful DNS zone transfer was obtained.

**Interpretation:** The target did not disclose its DNS zone through the tested AXFR requests. A failed transfer is a useful result to record, but it only describes the tested request and does not replace a complete DNS configuration review.

**Evidence:**  

![Figure 15](evidence/IMG_5027.png)
*Figure 15. DNS zone-transfer attempt showing that no zone records were returned.*

### Challenge 16 – Version Detection

Nmap service/version detection was performed against the target. The scan identified multiple services and versions, including:

- FTP: vsFTPd 2.3.4 on TCP port 21.
- SSH: OpenSSH 4.7p1 Debian 8ubuntu1 on TCP port 22.
- Telnet: Linux telnetd on TCP port 23.
- SMTP: Postfix smtpd on TCP port 25.
- DNS: ISC BIND 9.4.2 on TCP port 53.
- HTTP: Apache httpd 2.2.8 on TCP port 80.
- RPC: rpcbind on TCP port 111.
- SMB: Samba services on TCP ports 139 and 445.
- LDAP: OpenLDAP on TCP port 389.
- MySQL: MySQL 5.0.51a-3ubuntu5 on TCP port 3306.
- PostgreSQL: PostgreSQL 8.3.x on TCP port 5432.
- VNC: VNC protocol 3.3 on TCP port 5900.
- IRC: UnrealIRCd on TCP port 6667.
- AJP13: Apache JServ Protocol on TCP port 8009.
- HTTP/Tomcat: Apache Tomcat/Coyote JSP engine 1.1 on TCP port 8180.

**Finding:** The target exposed numerous services, including several older software versions.

**Interpretation:** Version detection provides useful information for vulnerability research and patch assessment. A version number alone does not confirm that a particular vulnerability is exploitable; further validation is required.

**Evidence:**  

![Figure 16](evidence/IMG_5090.png)
*Figure 16. Nmap service/version detection results for Metasploitable 2.*

### Challenge 17 – OS Detection

Nmap OS detection identified the target as a Linux system. The reported operating system range was Linux 2.6.9–2.6.33, with other scan output indicating a Linux 2.6.x system.

**Finding:** The target was fingerprinted as a Linux operating system, with a 2.6.x kernel range.

**Interpretation:** This result is consistent with the Metasploitable 2 environment. OS detection is an estimate based on network responses and may not identify the exact distribution or kernel build.

**Evidence:**  

![Figure 17](evidence/IMG_5091.png)
*Figure 17. Nmap operating system detection result.*

### Challenge 18 – Finger Enumeration

The finger service check was attempted. The connection was refused, so no logged-in user information was returned.

**Finding:** The finger enumeration attempt did not return user information because the connection was refused.

**Interpretation:** The service was not available through the tested connection. This is a negative enumeration result rather than evidence of exposed user information.

**Evidence:**  

![Figure 18](evidence/IMG_5092.png)
*Figure 18. Finger enumeration attempt showing that the connection was refused.*

### Challenge 19 – RPC Info

The `rpcinfo -p 10.0.2.4` command was used to list registered RPC programs. The output identified portmapper, NFS, mountd, status and nlockmgr services across TCP and UDP ports.

**Finding:** Several RPC-related services were registered on the target, including portmapper, NFS, mountd, status and nlockmgr.

**Interpretation:** RPC service information can reveal which remote services are available and which ports they use. This information can help map the target's network services and identify unnecessary exposure.

**Evidence:**  

![Figure 19](evidence/IMG_5093.png)
*Figure 19. RPC program and service enumeration results.*

### Challenge 20 – DNSSEC Enumeration

DNSSEC-related enumeration was attempted. The result recorded during the exercise was that no NSEC records were found.

**Finding:** No NSEC records were identified by the attempted DNSSEC enumeration.

**Interpretation:** The result means the tested query did not reveal an NSEC chain. It should not be interpreted as a complete assessment of the DNSSEC configuration.

**Evidence:**  

![Figure 20.1](evidence/IMG_5094.png)
*Figure 20.1. Performing DNSSEC enumeration against the target DNS service.*

![Figure 20.2](evidence/IMG_5095.png)
*Figure 20.2. Checking DNS responses for NSEC records.*

![Figure 20.3](evidence/IMG_5096.png)
*Figure 20.3. Examining the DNSSEC enumeration results.*

![Figure 20.4](evidence/IMG_5097.png)
*Figure 20.4. Final output showing the records identified during the enumeration.*

### Challenge 21 – Windapsearch LDAP

LDAP was investigated further using LDAP search commands. The service was identified as OpenLDAP 2.2.x–2.3.x on TCP port 389. The directory naming context was `dc=localdomain`, and the administrator entry was identified as `cn=admin,dc=localdomain`. The group search returned zero entries.

**Finding:** The LDAP directory disclosed its naming context and administrator distinguished name, but the attempted group search did not return group entries.

**Limitation:** The retained output supports LDAP enumeration, but it does not show the Windows Active Directory privileged groups listed as examples in the worksheet. Those groups are therefore not claimed as discovered.

**Evidence:**  

![Figure 21.1](evidence/IMG_5099.png)
*Figure 21.1. Identifying the OpenLDAP service running on TCP port 389 using Nmap.*

![Figure 21.2](evidence/IMG_5098.png)
*Figure 21.2. LDAP enumeration showing the dc=localdomain naming context and administrator distinguished name.*

### Challenge 22 – Correlation Table

SNMP enumeration was performed against the target machine at `10.0.2.4`\. The SNMP service responded to enumeration requests and provided information about the operating system, hardware, network interfaces, memory, file systems, running processes and network services\.

|No.|Information Enumerated  |Findings / Results                                                                                                                                                     |
|--:|------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|1  |Target IP Address       |`10.0.2.4`                                                                                                                                                             |
|2  |SNMP Service            |SNMP service successfully responded to enumeration requests.                                                                                                           |
|3  |Operating System        |Linux (Metasploitable 2).                                                                                                                                              |
|4  |CPU Information         |GenuineIntel 11th Gen Intel(R) Core(TM) i5-11300H @ 3.10GHz.                                                                                                           |
|5  |Network Interfaces      |`lo` (loopback) and `eth0` (Ethernet).                                                                                                                                 |
|6  |IP Addresses            |`10.0.2.4` and `127.0.0.1`.                                                                                                                                            |
|7  |Memory Information      |Physical memory, virtual memory, memory buffers, cached memory, shared memory and swap space were identified.                                                          |
|8  |File Systems            |Root directory (`/`) and boot directory (`/boot`) were identified.                                                                                                     |
|9  |Running Processes       |Processes such as `init`, `kthreadd`, `migration/0`, `ksoftirqd/0`, `watchdog/0` and `events/0` were discovered.                                                       |
|10 |Network Services / Ports|Ports 21, 23, 25, 80, 111, 139, 389, 445, 512, 513, 514, 1099, 1524, 2049, 3306, 5432, 5900, 6000, 6667, 8009 and 8180 were identified in the SNMP network information.|
|11 |TCP Connections         |TCP connection information involving `10.0.2.4` and `10.0.2.15` was displayed.                                                                                         |
|12 |SNMP Package            |The `snmp` package was already installed and up to date in Kali Linux.                                                                                                 |

**Finding:** The SNMP enumeration successfully retrieved information from the Metasploitable 2 target\. The results included system details, CPU information, network interfaces, IP addresses, memory information, file systems, running processes, network services and TCP connection information\.

**Interpretation:** The amount of information returned shows that SNMP can expose useful details about a system and its network configuration\. This information could help an administrator monitor the machine, but it could also assist an attacker during reconnaissance if SNMP access is not properly restricted\.

**Evidence:**

![Figure 22](evidence/IMG_5171.jpeg)
*Figure 22\. SNMP enumeration results showing system, hardware, process and network information collected from Metasploitable 2\.*

### Challenge 23 – DNS Cache Snooping

DNS cache snooping was included in the practical work. The retained evidence confirms that this challenge was attempted, but the exact command output and whether the tested record was cached are not preserved in the report materials available for this version.

**Finding:** A conclusive cached/not-cached result is not stated because the exact response is unavailable.

**Limitation:** The final submission should include the actual `dig` output if it is available. An IP response or an NXDOMAIN response should only be interpreted according to the query flags and the DNS server's response.

**Evidence:**  

![Figure 23.1](evidence/IMG_5036.png)
*Figure 23.1. Performing a non-recursive DNS query for example.com against the target DNS server (10.0.2.4). The response returned no answer records.*

![Figure 23.2](evidence/IMG_5038.png)
*Figure 23.2. Performing a non-recursive DNS query for google.com against the target DNS server (10.0.2.4). The response also returned no answer records.*

### Challenge 24 – Wireshark OS Detection

Wireshark was used to inspect a TCP packet exchanged between the target and the Kali machine. The selected packet was a SYN/ACK response from `10.0.2.4:80` to `10.0.2.15:45942`. The packet details showed a TTL value of 64 and a TCP window size of 5792 bytes.

**Finding:**
- Packet type: TCP SYN/ACK.
- Source: `10.0.2.4`, destination port 80.
- Destination: `10.0.2.15`, destination port 45942.
- TTL: 64.
- TCP window size: 5792 bytes.

**Interpretation:** The TTL value is consistent with a Linux/Unix host. The window-size value provides an additional fingerprinting clue, but it should not be used by itself to identify an exact operating system version.

**Evidence:**  

![Figure 24.1](evidence/0BBDEEEF-8595-47A9-AD9E-50019494E8E5.png)
*Figure 24.1. Identifying TCP SYN and SYN-ACK packets exchanged between Kali Linux (10.0.2.15) and Metasploitable 2 (10.0.2.4) using Wireshark.*

![Figure 24.2](evidence/5048D7CE-9A4D-47EA-B56C-311F77885AF0.png)
*Figure 24.2. Inspecting the IP header of the target's SYN-ACK packet and identifying a TTL value of 64.*

![Figure 24.3](evidence/631238AE-7C1E-423B-9186-EB3AD34B4B19.png)
*Figure 24.3. Inspecting the TCP header and identifying the SYN-ACK flags and window size of 5792 bytes.*

### Challenge 25 – IKE Scan VPN Fingerprinting

IKE scanning was attempted against the target using `ike-scan`. The scan did not receive a handshake or notification response. A UDP scan of ports 500 and 4500 reported both ports as closed.

**Finding:** No IKE response was obtained, and the tested IKE/IPsec ports were closed.

**Interpretation:** The test did not identify an active IKE VPN service on the target. Therefore, no authentication type, hash algorithm or encryption algorithm could be confirmed.

**Evidence:**  

![Figure 25.1](evidence/IMG_5105.png)
*Figure 25.1. Checking the target system's network configuration and verifying whether IKE-related UDP ports 500 and 4500 are listening.*

![Figure 25.2](evidence/IMG_5106.png)
*Figure 25.2. Performing IKE scanning against Metasploitable 2 (10.0.2.4). The scan returned no handshake or notification responses, while Nmap confirmed that UDP ports 500 and 4500 were closed.*

### Challenge 26 – Full Enumeration Profile

A full enumeration profile was prepared by combining information from multiple tools. The results included RPC program listings, NFS export information, SNMP service information, DNS and LDAP details, SMB shares and account enumeration, and service/version detection.

The SMB null-session check reported that anonymous login was successful. The share listing included `print$`, `tmp`, `opt`, `IPC$` and `ADMIN$`. The `tmp` share was listed as accessible, while access to some other shares was denied. The NFS export listing showed `/*`. RPC enumeration identified portmapper, NFS, mountd, status and nlockmgr. SNMP NSE identified UDP port 161 and returned `net-snmp` engine information. DNS identified BIND 9.4.2, while LDAP disclosed the `dc=localdomain` naming context.

The NTP check did not identify an accessible NTP service, and the earlier NTP scan reported UDP port 123 as closed.

**Finding:** The combined profile showed that the target exposed multiple network services and disclosed information through SMB, NFS, RPC, DNS, LDAP and SNMP enumeration.

**Interpretation:** Combining results provides a clearer picture of the target than relying on one scan. Some services returned useful information, while other tests returned negative or limited results. These differences are important and have been recorded rather than assuming every service was vulnerable.

**Evidence:**  

![Figure 26.1](evidence/IMG_5107.png)
*Figure 26.1. Enumerating RPC services on Metasploitable 2 using rpcinfo and Nmap to identify available RPC programs and services.*

![Figure 26.2](evidence/IMG_5108.png)
*Figure 26.2. Checking the NTP service on UDP port 123 using Nmap. The scan indicates that the port is closed.*

![Figure 26.3](evidence/IMG_5109.png)
*Figure 26.3. Identifying the SNMP service running on UDP port 161 and retrieving SNMP engine information from the target.*

![Figure 26.4](evidence/IMG_5110.png)
*Figure 26.4. Identifying the NFS export available on the target using showmount, which reveals the exported /* directory.*

![Figure 26.5](evidence/IMG_5111.png)
*Figure 26.5. Enumerating LDAP directory information and identifying the naming context dc=localdomain and supported LDAP features.*

![Figure 26.6](evidence/IMG_5112.png)
*Figure 26.6. Identifying the DNS service and retrieving the BIND version information, which indicates version 9.4.2.*

![Figure 26.7](evidence/IMG_5119.png)
*Figure 26.7. Enumerating SMB information, including the WORKGROUP name, target server details and available user accounts.*

![Figure 26.8](evidence/IMG_5121.png)
*Figure 26.8. Identifying available SMB shares, their access permissions and the target's password policy information.*

![Figure 26.9](evidence/IMG_5122.png)
*Figure 26.9. Retrieving additional SMB account information, including usernames and relative identifiers (RIDs), using enum4linux.*

![Figure 26.10](evidence/IMG_5123.png)
*Figure 26.10. Identifying open ports and running services on Metasploitable 2 using Nmap service detection.*

![Figure 26.11](evidence/IMG_5125.png)
*Figure 26.11. Identifying the target operating system as Linux 2.6.x and examining the versions of services running on the target.*

### Challenge 27 – IPv6 Discovery

IPv6 discovery was performed against the target. The target's link-local IPv6 address was identified as `fe80::a00:27ff:fe2c:2fb0`. Nmap IPv6 OS detection identified the host as Linux 2.6.x, with a reported range of Linux 2.6.18–2.6.34. The scan also identified open IPv6 services on ports 22 (SSH), 53 (DNS), 2121 (FTP) and 5432 (PostgreSQL).

**Finding:** The target responded over IPv6 and exposed several services through its link-local IPv6 address.

**Interpretation:** IPv6 should be included in network assessments because services may be reachable over IPv6 even when an assessment focuses mainly on IPv4. The results show that the target had an active IPv6 interface and reachable services.

**Evidence:**  

![Figure 27.1](evidence/IMG_5057.png)
*Figure 27.1. Identifying the IPv6 address configured on the Metasploitable 2 target using the `ip -6 addr` command.*

![Figure 27.2](evidence/IMG_5058.png)
*Figure 27.2. Performing an IPv6 scan using Nmap to identify open services (SSH, DNS, FTP and PostgreSQL) and fingerprint the target operating system as Linux 2.6.x.*

### Challenge 28 – NTP Trace

The NTP trace test was attempted using `ntptrace 10.0.2.4`. A follow-up Nmap service/version scan of UDP port 123 reported `123/udp closed ntp`.

**Finding:** The target did not provide an accessible NTP service on UDP port 123 during the test.

**Interpretation:** Since the NTP port was closed, the expected upstream time-server chain and stratum information could not be collected.

**Evidence:**  

![Figure 28](evidence/IMG_5128.png)
*Figure 28. NTP trace attempt and UDP port scan showing NTP as closed.*

### Challenge 29 – SMTP Enumeration via Nmap

SMTP enumeration was performed against TCP port 25 using the Nmap scripts `smtp-enum-users` and `smtp-open-relay`. The user-enumeration script returned the message `RCPT returned an unhandled status code`. The open-relay script reported that the server did not seem to be an open relay and that all tests failed.

**Finding:** SMTP was open on TCP port 25, but the user-enumeration script did not return a confirmed list of valid users. The open-relay test did not identify an open relay.

**Interpretation:** An open SMTP port does not automatically mean that the server allows unauthorised message relaying. The results should be reported as inconclusive user enumeration and no open relay detected by the test.

**Evidence:**  

![Figure 29](evidence/IMG_5059.png)
*Figure 29. SMTP enumeration results showing the script response and open-relay test.*

### Challenge 30 – Final CTF Enumeration

A final enumeration summary was prepared in `challenge30_summary.txt` for target `10.0.2.4`. The summary grouped the findings into 10 categories:

1. OS fingerprinting – Linux 2.6.x / Ubuntu-Debian.
2. Open ports – multiple open TCP ports identified using Nmap.
3. SMB enumeration – anonymous login successful; shares listed as `tmp`, `opt`, `print$`, `IPC$` and `ADMIN$`.
4. SNMP enumeration – SNMP identified on UDP port 161 and information retrieved.
5. DNS enumeration – ISC BIND 9.4.2 identified on TCP port 53.
6. LDAP enumeration – anonymous LDAP query returned directory information, including `dc=localdomain`.
7. NFS enumeration – export `/*` discovered.
8. SMTP enumeration – the final summary recorded VRFY results for `msfadmin` and `root`.
9. IPv6 enumeration – link-local IPv6 address responded to ping.
10. RPC enumeration – portmapper, NFS, mountd, status and nlockmgr identified.

**Finding:** The final summary recorded 10 enumeration categories for the target.

**Interpretation:** The final profile brought together findings from several protocols and tools. Some individual tests produced negative or limited results, such as the NTP and IKE checks, while other services disclosed useful information. The final summary is a consolidation of the observed enumeration categories, not a claim that every possible service was vulnerable.

**Evidence:**  

![Figure 30.1. Final Nmap service and OS enumeration](evidence/challenge30-nmap-final.png)
*Figure 30.1. Performing the final Nmap service and OS detection scan against Metasploitable 2 (10.0.2.4), identifying multiple open TCP ports, service versions and the Linux 2.6.x operating system.*

![Figure 30.2. Final CTF enumeration summary](evidence/challenge30-summary.png)
*Figure 30.2. Displaying the final CTF enumeration summary, consolidating findings from 10 categories, including OS fingerprinting, open ports, SMB, SNMP, DNS, LDAP, NFS, SMTP, IPv6 and RPC enumeration.*

## 6. Overall Analysis

The enumeration results show that Metasploitable 2 exposed a wide range of network services. The most useful information was obtained through service/version detection, SMB enumeration, NFS export discovery, RPC enumeration, LDAP queries, DNS identification and SNMP NSE scanning.

Several findings are worth highlighting:

- **Information disclosure:** SMB and LDAP revealed account, workgroup and directory information. SNMP also returned service/engine information.
- **Service exposure:** The target exposed services such as FTP, SSH, Telnet, SMTP, DNS, HTTP, SMB, LDAP, database services, VNC, IRC, RPC and NFS.
- **Potentially weak access configuration:** Anonymous FTP login succeeded, SMB anonymous login succeeded, and the NFS export list disclosed `/*`. These results require permission and access checks before concluding the full impact.
- **Negative results matter:** DNS zone transfer was not successful, the finger connection was refused, NTP was closed, and the IKE scan received no response. These results show that not every enumeration method returned useful information.
- **Cross-checking is important:** The earlier SNMPwalk test timed out, while the later SNMP NSE test identified UDP port 161 as open. Using more than one method helped provide a more complete picture.

Overall, the practical exercise showed that enumeration is an important early stage of vulnerability analysis. It helps identify exposed services, software versions and information that may assist a security assessor in understanding the target's attack surface.

## 7. Limitations

There were several limitations during the exercise:

1. Some services did not respond to the selected enumeration method.
2. Some Nmap scripts returned errors or unhandled status messages rather than a confirmed result.
3. Service and operating system version detection provides an estimate and may not identify the exact software build.
4. A service being open does not automatically prove that it is vulnerable.
5. Some challenge evidence, such as separate NetBIOS, fast-scan, manual SMTP VRFY/EXPN and DNS cache snooping output, was not retained in the material used to prepare this report. Those results have not been invented.
6. The results apply only to the lab configuration and may change if the virtual machine's network settings or services change.

## 8. Recommendations

Based on the findings, the following security improvements would reduce unnecessary information exposure:

- Disable services that are not required.
- Restrict anonymous FTP and SMB access.
- Review NFS export paths and client access permissions.
- Restrict LDAP anonymous queries to only the information that must be public.
- Limit SNMP access and use secure community/authentication settings.
- Keep exposed services updated and remove unsupported software versions.
- Restrict access to administrative and database services through firewall rules.
- Review IPv4 and IPv6 firewall policies together.
- Monitor service exposure and repeat vulnerability assessments after configuration changes.

These recommendations are general defensive measures based on the types of information identified during enumeration.

## 9. Conclusion

This lab provided practical experience in identifying hosts, scanning ports, detecting service versions and enumerating network protocols. Using Kali Linux against the Metasploitable 2 target helped demonstrate how much information can be collected from exposed services. The results included successful findings, limited responses and negative results. Recording all of these outcomes made the report more accurate and helped distinguish between a service being detected and a vulnerability being confirmed.

The final CTF summary documented 10 enumeration categories, including OS fingerprinting, open ports, SMB, SNMP, DNS, LDAP, NFS, SMTP, IPv6 and RPC. The exercise improved my understanding of how enumeration supports vulnerability analysis and why exposed services should be properly configured and monitored.

## 10. References

1. UniKL MIIT. (2026). *IKB21403 Vulnerability Analysis: Chapter 5 – Enumeration* [Lab worksheet].
2. Nmap Project. (n.d.). *Nmap Reference Guide*. https://nmap.org/book/man.html
3. Kali Linux. (n.d.). *Kali Linux Documentation*. https://www.kali.org/docs/
4. Wireshark Foundation. (n.d.). *Wireshark User’s Guide*. https://www.wireshark.org/docs/

---

## Evidence Image Checklist

Replace each evidence placeholder in this README with the corresponding screenshot before submission. Upload the screenshots into an `evidence` folder in the same GitHub repository and use relative image links, for example:

```markdown
![Figure 1. NetBIOS enumeration](evidence/challenge01-netbios.png)
```

Keep the figure number and caption directly below or in the image alt text. Use readable screenshots that show the command and its output. Do not include screenshots that expose passwords or unrelated personal information.
