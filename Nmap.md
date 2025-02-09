# Nmap

###  Nmap Flags

`-p` Specifies the port, ports or a range of ports

`-Pn` Skips host verification

`-sV` Provides software version detection

`-sC` Scans for scripts

`-O` Detects what port does what on what Operating system

`--traceroute` adds a traceroute command to the output

`-A` enables several flags including "-O", "-sV", "-sC", and --traceroute

`--open` Only shows hosts that have port 53 open (i.e., DNS service is running on them).

`-n` Skips DNS resolution

`-oG` Outputs the scan results in grepable format


### Nmap Scripts

Nmap Scan
`nmap -sn 10.0.5.2-50 -oG - | awk '/Up$/{print $2}' > sweep3.txt`

    Scans 10.0.5.2-50 for live hosts.
    Saves active IPs to sweep.txt.
    Uses grepable output (-oG -) and awk to extract IPs.

`sudo nmap -sL 10.0.5.0/24 --dns-servers 10.0.5.22| awk -F '[()]' '/\(/ {print $1, $2}' | sed 's/Nmap scan report for //'`

    sudo nmap -sL 10.0.5.0/24 --dns-servers 10.0.5.22: This scans all IP addresses in the 10.0.5.0/24 range (from 10.0.5.1 to 10.0.5.254), using the DNS server 10.0.5.22 to try resolving the IP addresses to hostnames.

    awk -F '[()]' '/\(/ {print $1, $2}': This processes the output from nmap and extracts the IP address and the resolved hostname (if available), by looking for lines with parentheses around the hostname.

    sed 's/Nmap scan report for //': This removes the text Nmap scan report for from each line, cleaning up the output.

`sudo nmap -p 53 --open -Pn -n -oG dns-servers2.txt 10.0.5.0/24`

    -p 53: Scans port 53, which is the port used by the DNS service.
    --open: Only shows hosts that have port 53 open (i.e., DNS service is running on them).
    -Pn: Skips host discovery (doesn’t check if hosts are alive). It assumes all hosts are up.
    -n: Skips DNS resolution (doesn’t resolve IP addresses to hostnames).
    -oG dns-servers2.txt: Outputs the scan results in grepable format to a file called dns-servers2.txt. This format is useful for further processing or filtering.
    10.0.5.0/24: The target network range (from 10.0.5.1 to 10.0.5.254).

