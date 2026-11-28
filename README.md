# suricata-dns-spoofing-lab
Multi-segment DNS spoofing simulation and Suricata 8.0.3 IDS detection lab (Group-1 module) using Kali Linux, Ettercap, Windows 10, and Ubuntu.
Overview

Built a segmented virtualized lab environment to simulate DNS spoofing/redirection traffic, configure custom Suricata 8.0.3 intrusion detection rules, and verify real-time alert logging across network segments.

Topology & Node Addressing

Central Router (Router-VM): Connects the segmented virtual network paths.

Kali Linux (Attacker): 10.10.1.5/24 (Gateway: 10.10.1.1, interface eth0) — runs subnet scanning, unified sniffing, Ettercap (dns_spoof plugin), and Python 3 UDP test packets.

Windows 10 (Victim): 172.16.1.15 (Gateway: 172.16.1.1) — simulated client host with hosts file edit testing and PowerShell UDP test packets.

Suricata Monitor (Ubuntu / SIEM-OSSIM): 172.16.1.20/24 (Gateway: 172.16.1.1, interface ens33) — runs Suricata 8.0.3 in daemon mode (-D) and logs alerts to /var/log/suricata/fast.log.

Lab Steps & Verification

Configure & Start Suricata IDS: Added rules to /etc/suricata/rules/local.rules (sid:1000001 for ICMP traffic and sid:1000002 for local DNS spoofing patterns containing 10.10.1.5), removed stale /var/run/suricata.pid files when restarting, started Suricata with -c /etc/suricata/suricata.yaml -i ens33 -D, and monitored /var/log/suricata/fast.log.

Run Ettercap & DNS Spoof Plugin: Launched Ettercap on Kali (eth0), scanned the subnet, enabled unified sniffing, and activated the dns_spoof plugin.

Simulate Redirection & Test Traffic: Added a microsoft.com -> 10.10.1.5 entry in C:\Windows\System32\drivers\etc\hosts as a controlled sandbox step, then sent UDP port-53 test payloads from Kali (Python 3 socket) and Windows 10 (PowerShell System.Net.Sockets.UdpClient).

Confirm Alert Logging: Verified /var/log/suricata/fast.log recorded ICMP Ping Traffic Detected and LOCAL DNS Spoofing Attempt alerts in real time.

Screenshots

Add your sanitized screenshots to a screenshots/ folder in your repository and uncomment/update the paths below:

![Simulated Network Topology](screenshots/topology.png)

![Suricata Rules and Fast Log](screenshots/suricata-fast-log.png)

Key Takeaways

Custom Suricata rules (sid + content matching) provide fast, auditable visibility into ICMP and DNS-spoofing-style traffic in fast.log.

Clearing stale PID files before restarting the daemon avoids startup collisions during rule iteration.

Editing the local hosts file and sending synthetic UDP payloads demonstrated end-to-end packet flow and detection safely inside an isolated lab.

