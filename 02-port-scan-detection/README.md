# Project 2: Port Scan Detection Engineering Lab

## 📌 Project Overview
The goal of this project was to simulate network reconnaissance (port scanning) and engineer a SIEM detection rule to identify the activity. A key focus of this lab was overcoming **log visibility gaps** in default operating system configurations and implementing **false positive reduction**.

## 🛠️ Lab Architecture
*   **Attacker:** Kali Linux (`192.168.56.101`)
*   **Target:** Metasploitable 2 (`192.168.56.102`)
*   **SIEM:** Splunk Enterprise
*   **Tools Used:** Nmap, Tcpdump, SSH, Splunk SPL

---

## 🔍 Phase 1: Attack Simulation & Visibility Gap

### 1. Nmap Execution
I initiated Nmap scans from the Kali machine against the Metasploitable target to generate reconnaissance traffic:
*   `sudo nmap -sS 192.168.56.102`
*   `sudo nmap -p- 192.168.56.102`

<img width="1072" height="562" alt="Screenshot 2026-12-05 151550" src="https://github.com/user-attachments/assets/b0114a63-baf0-481d-af4a-e05bc6851f9d" />
<img width="920" height="690" alt="Screenshot 2026-12-05 151529" src="https://github.com/user-attachments/assets/a9b5bdc5-6957-4d35-aa08-a6935a87bc33" />


### 2. The Visibility Gap
While monitoring the target's default `/var/log/syslog`, I discovered a critical limitation: **the default Linux syslog did not capture the destination port numbers** of the incoming SYN packets. It only logged standard DHCP background noise.

<img width="727" height="377" alt="Screenshot 2026-12-05 153225" src="https://github.com/user-attachments/assets/55768a7f-17e9-4323-a2bd-c20d0cf0d28e" />


*Why this matters:* Without port numbers, a SIEM cannot detect the breadth of a port scan. This highlighted the real-world necessity of network-based detection when host-based logs are insufficient.

### 3. The Solution: Tcpdump
To bypass the syslog limitation, I utilized `tcpdump` on the target machine to capture raw network traffic:
```bash
sudo tcpdump -i eth0 -n > ~/nmap_scan.log
[<img width="725" height="402" alt="Screenshot 2026-12-05 153408" src="https://github.com/user-attachments/assets/06f503e3-06dc-4a22-8a00-ddb7248fb3fd" />
]

```
(This output clearly shows the Kali IP sending SYN packets to hundreds of unique ports).

## 📊 Phase 2: SIEM Detection Engineering
I ingested the 
nmap_scan.log
 file into Splunk. Because the raw text format of tcpdump does not have pre-defined fields, I used regular expressions (rex) to parse the data, followed by a stats command to count unique ports per source IP.

Detection Query (SPL):

spl
index=main sourcetype=nmap_capture
| rex "IP (?<src_ip>\d+\.\d+\.\d+\.\d+)\.\d+ > (?<dest_ip>\d+\.\d+\.\d+\.\d+)\.(?<dest_port>\d+):"
| stats dc(dest_port) as unique_ports values(dest_port) as port_list by src_ip
| where unique_ports > 20
<img width="1917" height="920" alt="Screenshot 2026-12-05 160633" src="https://github.com/user-attachments/assets/eb8467b2-788a-46c1-b250-f476c850bd5f" />


Evidence: The SIEM successfully identified the scan, aggregating 926 unique ports targeted by the Kali IP, well above the alerting threshold.

🛡️ Phase 3: False Positive Reduction (Tuning)
A raw threshold rule (unique_ports > 20) will generate massive alert fatigue in a production environment due to legitimate scanners, monitoring tools, and gateway traffic.

To engineer a high-fidelity alert, I applied the following tuning to the query:

Static Exclusions: Added | where src_ip!="192.168.56.1" to filter out the network gateway.

Thresholding: Established a baseline where normal traffic rarely exceeds 20 unique ports in a short window, while aggressive scans hit hundreds.

Final Tuned Query:

spl
index=main sourcetype=nmap_capture
| rex "IP (?<src_ip>\d+\.\d+\.\d+\.\d+)\.\d+ > (?<dest_ip>\d+\.\d+\.\d+\.\d+)\.(?<dest_port>\d+):"
| where src_ip!="192.168.56.1" 
| stats dc(dest_port) as unique_ports values(dest_port) as port_list by src_ip
| where unique_ports > 20
