# Network Information Gathering, Monitoring and Troubleshooting Using NirSoft Tools

**Course:** Cybersecurity Practical  
**Date performed:** 20 December 2026  
**Environment:** Windows 11 Pro, Wi‑Fi connection on a home network (my own network)

> **Privacy note:** All screenshots in this report were redacted before publishing. Private IP addresses, IPv6 addresses, MAC addresses, adapter GUIDs, gateway/DHCP/DNS server addresses and the taskbar were blurred or cropped. Only public internet servers (for example `8.8.8.8`, `1.1.1.1`) remain visible.

---

## Table of Contents
1. [Introduction to NirSoft](#1-introduction-to-nirsoft)
2. [Networking Concepts](#2-networking-concepts)
3. [Tools and Their Functions](#3-tools-and-their-functions)
4. [Practical Implementation](#4-practical-implementation)
5. [Screenshots](#5-screenshots)
6. [Observations and Findings](#6-observations-and-findings)
7. [Network Security Recommendations](#7-network-security-recommendations)
8. [Conclusion](#8-conclusion)
9. [Appendix: Viva Preparation](#appendix-viva-preparation)

---

## 1. Introduction to NirSoft

NirSoft is a collection of small, free Windows utilities created by Nir Sofer, available at [nirsoft.net](https://www.nirsoft.net). Most tools are **portable**: they need no installation and run directly from a downloaded ZIP. The network tools used in this project help to:

- see which devices are on a network,
- see which programs use which ports,
- capture and inspect network traffic and DNS queries,
- read network adapter details,
- test whether hosts are reachable.

All tools were downloaded only from the official NirSoft website and run in a controlled setting on my own network.

**Objectives of this project**

1. Identify network adapters and their configuration.
2. Discover devices on a local network.
3. Identify IP and MAC addresses.
4. Monitor active TCP connections.
5. Understand open and listening ports.
6. Examine DNS queries and responses.
7. Collect Wi‑Fi network information.
8. Prepare a basic network audit report.

---

## 2. Networking Concepts

| Concept | Meaning |
|---|---|
| **IP address** | Logical address of a device on a network. Private ranges (such as `192.168.x.x`) are used inside a home network; public addresses are used on the internet. |
| **MAC address** | Hardware address of a network adapter, fixed by the manufacturer and used on the local network segment. |
| **DNS** | Translates domain names (`google.com`) into IP addresses. Uses UDP port 53 by default. |
| **DHCP** | Automatically gives devices an IP address, gateway and DNS server for a limited lease time. |
| **TCP** | Connection‑oriented, reliable protocol (used by HTTPS, HTTP). |
| **UDP** | Connectionless, faster protocol with no delivery guarantee (used by DNS, streaming). |
| **ICMP** | Control protocol used by `ping` to test reachability. |
| **Port** | Number that identifies a service on a device, for example 80 (HTTP), 443 (HTTPS), 53 (DNS). |
| **Listening port** | A port where a program is waiting for incoming connections. |
| **Established connection** | An active, open connection between two endpoints. |
| **Latency** | Time taken for a packet to travel to a host and back, measured in milliseconds. |

---

## 3. Tools and Their Functions

| # | Tool | Function | Used for |
|---|---|---|---|
| 1 | **Wireless Network Watcher** | Scans the local network and lists connected devices | Device discovery: IP, MAC, device name |
| 2 | **CurrPorts** | Lists open TCP/UDP ports and the process using each | Finding which application uses which port |
| 3 | **NetworkTrafficView** | Captures packets and shows traffic statistics | Observing TCP, UDP, ICMP, source and destination |
| 4 | **DNSQuerySniffer** | Captures DNS queries and responses | Seeing domains, record types, response times |
| 5 | **AdapterWatch** | Shows adapter and protocol statistics | IP, MAC, DNS, gateway, bytes sent/received |
| 6 | **PingInfoView** | Pings several hosts at the same time | Checking reachability and latency |

---

## 4. Practical Implementation

> **Preparation:** Tools that capture packets (NetworkTrafficView, DNSQuerySniffer) must be **run as Administrator** and need a capture driver. I installed **Npcap** (with WinPcap API‑compatible mode), set **Capture Method → WinPcap / Npcap Driver** (F9), and selected the **Wi‑Fi adapter** that carries my internet traffic. Selecting a virtual adapter (VMware) or an unplugged Ethernet adapter shows nothing.

### Practical 1: Network device discovery (Wireless Network Watcher)
1. Connected the computer to my own Wi‑Fi network.
2. Downloaded and opened Wireless Network Watcher.
3. Selected the correct network adapter.
4. Started scanning.
5. Observed the connected devices.
6. Recorded IP addresses, MAC addresses and device names.
7. Exported the results to a CSV file.

*Result:* see [Section 6](#6-observations-and-findings) (to be filled in after the screenshot is added).

### Practical 2: Open port investigation (CurrPorts)
1. Ran CurrPorts as Administrator.
2. Observed active connections.
3. Identified local IP addresses.
4. Identified local and remote ports.
5. Noted TCP and UDP connections.
6. Identified the process name for each connection.
7. Prepared a port investigation list.

*Result:* see [Section 6](#6-observations-and-findings) (to be filled in after the screenshot is added).

### Practical 3: Network traffic monitoring (NetworkTrafficView)
1. Opened NetworkTrafficView as Administrator.
2. Selected the active Wi‑Fi adapter.
3. Started packet capture.
4. Opened a browser.
5. Visited a permitted website.
6. Observed source and destination IP addresses.
7. Identified TCP, UDP and ICMP traffic.

### Practical 4: DNS investigation (DNSQuerySniffer)
1. Opened DNSQuerySniffer as Administrator and selected the Wi‑Fi adapter.
2. Started monitoring.
3. Opened Command Prompt and ran `nslookup google.com`.
4. Observed the DNS queries.
5. Identified the queried domain and record type.
6. Noted the response code and response time.

### Practical 5: Network adapter investigation (AdapterWatch)
1. Opened AdapterWatch.
2. Identified the active adapter (the Wi‑Fi adapter, status *Operational*).
3. Recorded its IPv4 address, MAC address, DNS server and gateway.
4. Observed bytes sent and received.
5. Compared the values with the output of `ipconfig /all`.

### Practical 6: Network connectivity testing (PingInfoView)
1. Opened PingInfoView.
2. Added the permitted hosts `8.8.8.8`, `1.1.1.1` and `google.com`.
3. Started the ping test.
4. Observed successful and failed responses.
5. Recorded the response times.
6. Compared the results.

---

## 5. Screenshots

All screenshots are redacted (see privacy note above).

### 5.1 Wireless Network Watcher
> 📷 *Screenshot to be added:* `images/01_wireless_network_watcher.png`  
> (Blur the IP address and MAC address columns before uploading.)

### 5.2 CurrPorts
![CurrPorts showing active TCP/UDP ports and processes](images/02_currports.png)  
*Figure 2: Active TCP/UDP ports with their processes. Local and remote IP addresses, the Windows user name in file paths, and the computer name in the Remote Host column are blurred.*

### 5.3 NetworkTrafficView
![NetworkTrafficView capture showing TCP and UDP traffic](images/03_networktrafficview.png)  
*Figure 3: Captured TCP and UDP traffic on the Wi‑Fi adapter. Local and IPv6 addresses are blurred.*

### 5.4 DNSQuerySniffer
![DNSQuerySniffer showing DNS queries and responses](images/04_dnsquerysniffer.png)  
*Figure 4: DNS queries (HTTPS, AAAA and A record types) with response code, duration and returned records. The local IP in the title bar is blurred.*

### 5.5 AdapterWatch
![AdapterWatch showing seven network adapters](images/05_adapterwatch.png)  
*Figure 5: Network adapter details for all seven adapters. Adapter GUIDs, MAC addresses, IP addresses, gateway, DHCP, WINS and DNS server values are blurred.*

### 5.6 PingInfoView
![PingInfoView showing ping results for several hosts](images/06_pinginfoview.png)  
*Figure 6: Ping results for `1.1.1.1`, `8.8.8.8` and `google.com`. The row named "and" shows a failed test caused by a typing mistake (see findings).*

---

## 6. Observations and Findings

### 6.1 Device discovery (Wireless Network Watcher)
- Number of devices connected: **\_\_\_** *(fill in from screenshot)*
- Router IP address: *identified as the default gateway (private IP, not published)*
- Device types identified: **\_\_\_** *(for example phone, laptop, TV)*
- Any unknown devices: **\_\_\_**

### 6.2 Open ports (CurrPorts)
CurrPorts reported **160 total ports** and **6 remote connections** at the time of the capture.

| Observation | Detail |
|---|---|
| Applications using **port 443 (https)** | `chrome.exe`, `Claude.exe`, Google Drive (`GoogleDriveFS`) and Microsoft OneDrive. All have *Established* connections to remote servers. |
| Applications using **port 80 (http)** | Two processes from **360 Total Security** (`QHActiveDefense`, `QHSafeTray`) connected to cloud servers (`ec2-…` hostnames). This matches the unencrypted HTTP connection seen in NetworkTrafficView. |
| Listening TCP ports | `lsass.exe` (49664), `PostgreSQL` (5432), Google Drive (7679), OneDrive (42050), `jhi_service` (49670), `services.exe` (49678) |
| UDP port 5353 | Used by Chrome, Claude and Copilot. This is **mDNS** (multicast DNS) for local name discovery. |
| Processes seen | Chrome, Claude, Copilot, Google Drive, OneDrive, PostgreSQL, 360 Total Security, and Windows system services |

**Listening vs. established:** a *listening* port is waiting for incoming connections (the **State** column says *Listening*, with no remote address). An *established* connection is an active session with a remote address and byte counters.

**Security notes from CurrPorts**
- **PostgreSQL on port 5432** is listening on all interfaces (`0.0.0.0`), so other devices on the network could try to reach it. It should be limited to `localhost` if it is only used locally.
- Port 80 traffic from a security product is unencrypted HTTP. It is worth knowing which programs still use HTTP.

### 6.3 Network traffic (NetworkTrafficView)

| Observation | Detail |
|---|---|
| Protocols seen | IPv4 and IPv6; **TCP** and **UDP**. No ICMP appeared during this capture because no ping was running. |
| HTTPS traffic | TCP connections with destination port **443** (service name `https`), status *Connected*. Remote servers included a cloud server and a Microsoft (OneDrive) service. |
| DNS traffic | UDP traffic on port **53** (service name `domain`) between my computer and the local router, which acts as the DNS server. |
| IPv6 UDP traffic on port 443 | Probably QUIC (HTTP/3), which uses UDP instead of TCP. |
| Unencrypted traffic | One TCP connection on port **80 (http)** to an external server. HTTP is not encrypted. |

**Source vs. destination IP:** the *source* IP is the address that sends a packet; the *destination* IP is the address that receives it. In a single connection the two swap places for the request and the reply, which is why each conversation appears twice.

### 6.4 DNS queries (DNSQuerySniffer)
- Captured on the **Wi‑Fi adapter** (shown in the window title).
- Domains queried included `accounts.google…` and `beacons.gcp.gvt…` (background Google services).
- Record types observed: **A** (IPv4 address), **AAAA** (IPv6 address) and **HTTPS** (service binding information).
- Every query returned response code **Ok**.
- Response duration: about **16 ms** for A and AAAA queries from the DNS server; **0.000 ms** for some HTTPS queries, which suggests a locally cached or very fast answer.
- The `beacons…` queries returned a **CNAME** (an alias) pointing to another hostname, followed by the final A record. This shows how one name can redirect to another.

**What is an A record?** It maps a domain name to an IPv4 address. **Purpose of DNS:** to let people use names instead of numbers by translating domain names into IP addresses.

> **Note:** Running `nslookup google.com` while the sniffer is active will show a `google.com` query in the list. Add a screenshot of that if required by the practical.

### 6.5 Adapter information (AdapterWatch)
AdapterWatch listed **7 adapters**:

| Adapter | Status | Notes |
|---|---|---|
| Bluetooth Device (Personal Area Network) | Non Operational | No traffic |
| Realtek Gaming GbE Family Controller (Ethernet) | Non Operational | Cable not connected, 0 bytes |
| VMware Virtual Ethernet Adapter (VMnet1) | Operational | Virtual adapter, very little traffic |
| VMware Virtual Ethernet Adapter (VMnet8) | Operational | Virtual adapter, very little traffic |
| **Realtek 8852BE‑VT Wireless LAN WiFi 6** | **Operational** | **Active adapter** |
| Two further adapters | Not visible in screenshot | |

**Active Wi‑Fi adapter details**

| Property | Value |
|---|---|
| DHCP enabled | Yes |
| Interface speed | 144,400,000 bits/s (about 144 Mbps) |
| MTU | 1500 |
| Received data | 3,714,145,788 bytes (about 3.46 GB) |
| Sent data | 185,187,688 bytes (about 177 MB) |
| Received unicast packets | 2,678,168 |
| Sent unicast packets | 1,943,277 |
| Discarded packets | 0 |
| DHCP lease | Obtained 19‑12‑2026 22:26:53, expires 20‑12‑2026 22:26:53 (24 hours) |
| Gateway, DHCP server and DNS server | The same private address, meaning the **router** performs all three roles *(not published)* |

**Comparison with `ipconfig /all`:** the IPv4 address, MAC address, gateway and DNS server shown in AdapterWatch should match the output of `ipconfig /all`. *(Add your own comparison here.)*

**Useful lesson:** the machine has several adapters, including virtual VMware ones. Packet capture tools show **nothing** if they are set to the wrong adapter. Selecting the active Wi‑Fi adapter fixed this.

### 6.6 Connectivity testing (PingInfoView)

| Host | Resolved IP | Result | Ping time | TTL |
|---|---|---|---|---|
| `1.1.1.1` (one.one.one.one) | 1.1.1.1 | Succeeded, 0% failed | 5.984 ms | 59 |
| `8.8.8.8` (dns.google) | 8.8.8.8 | Succeeded, 0% failed | 5.870 ms | 120 |
| `google.com` | 142.251.106.100 | Succeeded, 0% failed | 28.487 ms | 117 |
| `and` | none | **Bad Host Name**, 100% failed | none | none |

- All three real hosts were reachable. The DNS servers `1.1.1.1` and `8.8.8.8` responded fastest (about 6 ms). `google.com` took longer (about 28 ms), likely because the address returned is a web server farther away.
- The row **"and"** is not a real host. The word was accidentally added as a host when the host list was typed. The status *Bad Host Name* means the name could not be resolved. It is a useful example of a failure, but it should be removed if a clean result is wanted.
- Each host was pinged only **once**, so the "average" equals a single measurement. Longer testing gives a more meaningful average.

**Latency:** the time a packet takes to reach a host and return. **Request Timed Out:** no reply arrived in time, which can mean the host is down, blocked by a firewall, or the network path has a problem.

---

## 7. Network Security Recommendations

1. **Check for unknown devices regularly** with Wireless Network Watcher. Unknown MAC addresses may mean someone is using your Wi‑Fi.
2. **Use a strong Wi‑Fi password** (WPA2/WPA3) and change the default router password.
3. **Close or disable unused ports and services.** Review CurrPorts regularly for unexpected listening ports. Bind local services such as PostgreSQL to `localhost` instead of all interfaces.
4. **Prefer HTTPS over HTTP.** The capture showed an unencrypted HTTP (port 80) connection; its contents could be read by anyone on the path.
5. **Do not kill processes or close connections** unless you understand what they do.
6. **Monitor DNS activity.** Unexpected or strange domain names can reveal malware or tracking.
7. **Disable unused network adapters** (virtual, Bluetooth) to reduce the attack surface.
8. **Keep Windows and drivers up to date**, and keep a firewall enabled.
9. **Download tools only from official sources** and scan them before running.
10. **Do not publish raw screenshots.** IP addresses, MAC addresses and adapter IDs can identify a device or network, so redact them first.

---

## 8. Conclusion

This project used six NirSoft utilities to collect and analyse network information in a real environment. I identified the active network adapter and its configuration, observed TCP and UDP traffic including HTTPS, DNS and one unencrypted HTTP connection, examined DNS queries with A, AAAA and HTTPS records, and tested connectivity to public hosts with latency of roughly 6 to 28 ms.

Key lessons were:
- Packet capture tools need Administrator rights, a capture driver such as Npcap, and the **correct adapter**, otherwise they show nothing.
- Encrypted (HTTPS) traffic hides its content, so capturing packets does not automatically reveal passwords or messages.
- Network monitoring is important in cybersecurity because it helps detect unknown devices, unexpected connections and suspicious DNS activity.

All work was done only on my own network, with permitted websites and public test hosts.

---

## Appendix: Viva Preparation

1. **What is NirSoft?** A set of free, small Windows utilities, many for networking and system information.
2. **IP vs. MAC address?** An IP address is a logical, changeable address used for routing; a MAC address is a hardware address of the adapter used on the local network.
3. **What is a TCP port?** A numbered endpoint that identifies a service on a device.
4. **TCP vs. UDP?** TCP is connection‑based and reliable; UDP is connectionless and faster but has no delivery guarantee.
5. **What is DNS?** The system that translates domain names into IP addresses.
6. **What is a network adapter?** The hardware or virtual component that connects a device to a network.
7. **What is network traffic monitoring?** Observing and analysing packets and connections on a network.
8. **Purpose of CurrPorts?** To show open TCP/UDP ports and which process uses each.
9. **How does Wireless Network Watcher identify devices?** It scans the local network and reads the IP and MAC addresses and names that devices respond with.
10. **Ping vs. packet capture?** Ping actively tests whether a host responds; packet capture passively records the traffic passing through an adapter.
11. **What is a listening port?** A port where a program waits for incoming connections.
12. **Why is monitoring important in cybersecurity?** It reveals unauthorised devices, suspicious connections and abnormal activity early.
