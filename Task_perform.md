# Network Information Gathering, Monitoring and Troubleshooting Using NirSoft Tools

## 1. Introduction

This repository contains my Cybersecurity practical work using six NirSoft tools on Windows 11. The purpose of this practical was to understand how network monitoring, information gathering, and troubleshooting work in a real network environment.

I performed these activities on my own Wi-Fi network and explored connected devices, active ports, network traffic, DNS queries, network adapters, and connectivity.

## 2. Tools Used

1. Wireless Network Watcher
2. CurrPorts
3. NetworkTrafficView
4. DNSQuerySniffer
5. AdapterWatch
6. PingInfoView

## 3. Practical Implementation (Step by Step)

### Practical 1: Wireless Network Watcher

**Aim:** To identify devices connected to the local Wi-Fi network.

**Steps:**
1. Connected my laptop to my personal Wi-Fi network.
2. Downloaded and opened Wireless Network Watcher.
3. Selected the correct network adapter.
4. Started scanning the network.
5. Observed the list of connected devices.
6. Checked the IP addresses, MAC addresses, and device names.
7. Exported the scanning results into a CSV file.

**Learning Outcome:** Understood how to discover devices connected to a local network.

### Practical 2: CurrPorts

**Aim:** To identify open ports, active connections, and the applications using them.

**Steps:**
1. Opened CurrPorts with Administrator privileges.
2. Observed the active network connections.
3. Checked the local and remote IP addresses.
4. Identified local and remote port numbers.
5. Observed TCP and UDP connections.
6. Checked which processes were using particular ports.
7. Identified listening ports and established connections.

**Observations:**
- HTTPS connections were observed on port 443.
- PostgreSQL was listening on port 5432.
- UDP port 5353 was used for multicast DNS (mDNS).
- Different applications and Windows services were using network ports.

**Learning Outcome:** Understood how applications communicate through ports and how to identify active network connections.

### Practical 3: NetworkTrafficView

**Aim:** To capture and monitor network traffic.

**Steps:**
1. Opened NetworkTrafficView with Administrator privileges.
2. Selected the active Wi-Fi network adapter.
3. Started packet capture.
4. Opened a web browser.
5. Visited a permitted website.
6. Observed the source and destination IP addresses.
7. Identified TCP, UDP, and other network traffic.
8. Checked the destination ports and traffic statistics.

**Observations:**
- TCP traffic was observed on destination port 443 (HTTPS).
- UDP traffic was observed on port 53 (DNS).
- HTTP traffic was observed on port 80.
- Both IPv4 and IPv6 traffic were visible.

**Learning Outcome:** Understood how network packets travel between devices and external servers.

### Practical 4: DNSQuerySniffer

**Aim:** To monitor DNS queries and responses.

**Steps:**
1. Opened DNSQuerySniffer with Administrator privileges.
2. Selected the active Wi-Fi adapter.
3. Started DNS monitoring.
4. Opened Windows Command Prompt.
5. Executed the following command:

   `nslookup google.com`

6. Observed the DNS queries in DNSQuerySniffer.
7. Identified the queried domain names.
8. Checked DNS record types such as A, AAAA, and HTTPS.
9. Observed response codes and response times.

**Observations:**
- DNS queries for Google-related services were captured.
- A records were used for IPv4 addresses.
- AAAA records were used for IPv6 addresses.
- DNS responses showed successful results.

**Learning Outcome:** Understood how DNS converts domain names into IP addresses and how DNS requests and responses can be monitored.

### Practical 5: AdapterWatch

**Aim:** To examine network adapter information and statistics.

**Steps:**
1. Opened AdapterWatch.
2. Identified the available network adapters.
3. Checked the status of each adapter.
4. Identified the active Wi-Fi adapter.
5. Observed IPv4 and MAC address information.
6. Checked the DNS server and default gateway.
7. Observed the amount of data sent and received.
8. Compared the network information with the Windows `ipconfig /all` command.

**Observations:**
- Seven network adapters were listed.
- The Realtek Wi-Fi adapter was operational.
- VMware virtual adapters were also visible.
- The Wi-Fi adapter showed approximately 144 Mbps interface speed.
- Data sent and received could be monitored.

**Learning Outcome:** Understood network adapter configuration, interface status, and data transfer statistics.

### Practical 6: PingInfoView

**Aim:** To test network connectivity and observe response times.

**Steps:**
1. Opened PingInfoView.
2. Added the following hosts:
   - `8.8.8.8`
   - `1.1.1.1`
   - `google.com`
3. Started the ping test.
4. Observed the responses from each host.
5. Checked the response time in milliseconds.
6. Compared the connectivity results.
7. Identified successful and failed ping requests.

**Observations:**
- Google DNS (8.8.8.8) responded successfully.
- Cloudflare DNS (1.1.1.1) responded successfully.
- Google.com was also reachable.
- Response times were approximately 6–28 ms.
- An incorrectly entered hostname resulted in a Bad Host Name error.

**Learning Outcome:** Understood how ping testing helps identify network reachability and measure latency.

## 4. Key Learning Outcomes

Through these practicals, I learned:

1. How to identify devices connected to a local network.
2. How to monitor active TCP and UDP ports.
3. How to capture and observe network traffic.
4. How DNS queries and responses work.
5. How to examine network adapter configurations.
6. How to test connectivity using IP addresses and domain names.
7. How network monitoring tools help with basic troubleshooting and security analysis.

## 5. Repository Contents

- Practical report containing detailed procedures and observations.
- Screenshots of all six NirSoft tools.
- Network monitoring results and findings.

**Note:** The practical report and screenshots are uploaded directly to this GitHub repository. Screenshots are included as repository files rather than external image links.

## 6. Privacy and Disclaimer

All practical activities were performed on my own Wi-Fi network for educational purposes.

Before uploading, sensitive information such as private IP addresses, MAC addresses, adapter GUIDs, and network details was blurred or hidden to protect privacy.

The tools used in this practical were downloaded from the official NirSoft website.

Official Website: https://www.nirsoft.net/

---

**Project Purpose:** This practical helped me gain hands-on experience with Windows network monitoring, information gathering, connectivity testing, and basic network troubleshooting as part of my cybersecurity learning.
