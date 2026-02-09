# Nmap
**Nmap**: is a great utility for doing active reconnaissance on a network. Leveraging protocols in unique ways, nmap can reveal active hosts, open ports on those hosts, active running services, and other information. 
 * Note: Make sure to always run nmap as `sudo` to ensure the tool will function properly.

# Switches and Options
`-p` - Specify a specific port or range of ports \
 * Example, specify a range of ports to scan: `sudo nmap <target> -p 1-6000` \
* Example, specify a series of non-consecutive ports to scan: `sudo nmap <target> -p 80,443,3389,6767` \
* Example, specify only one port to scan: `sudo nmap <target> -p 80`

`-sV` - Enables version detection on ports. 

`-A` - Enables several options including OS detection, version detection, script scanning, and traceroute.

`-sU` - Enables UDP scan

`-sS` - Enable TCP SYN scan (default TCP scan)