# Active reconnaissance
* Actively searching for points of entry and interacting with target network
  * Finding live hosts with pinging (icmp) or network scans (tcp/udp)
  * Finding open ports
  * Can determine potential firewall rules and IDS practices based on scan tool outputs (for example if all your pings are blocked, you know they may be blocking ICMP on their firewall (idk))

* Finding live hosts:
  * ICMP pinging should be your first step
    * Pros: Simple and fast
    * Cons: Noisy and obvious, commonly blocked protocol, not all systems will respond anyways (think default windows config)
  * NMAP Scan for open udp/tcp ports
    * Shows great stuff like: active hosts, listening ports, services, user agents, user credentials
    * More tuneable - can be quieter than pinging for example
    * Use different scan types aside from just SYN to attempt to evade common firewall rules (ACK, FIN, XAMS, etc)
<img width="649" height="412" alt="image" src="https://github.com/user-attachments/assets/da4b1f16-e9da-475f-8687-640f8401e027" />

* ARP ping host discovery
  * Can work around networks where ICMP pinging is not possible

* Scan Timing:
    * Be careful how aggressive you are, many firewalls and so on will watch for rapid pings or suspicious traffic.
<img width="649" height="412" alt="image" src="https://github.com/user-attachments/assets/bd5a5f44-765e-4d8e-af3f-276c1ee7cdfe" />
