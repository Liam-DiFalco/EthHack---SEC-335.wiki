# Nmap

###  Nmap Flags

`-p` Specifies the port, ports or a range of ports

`-Pn` Skips host verification

`-sV` Provides software version detection

`-sC` Scans for scripts

`-O` Detects what port does what on what Operating system

`--traceroute` adds a traceroute command to the output

`-A` enables several flags including "-O", "-sV", "-sC", and --traceroute


### Nmap Scripts

Nmap Scan
`nmap -sn 10.0.5.2-50 -oG - | awk '/Up$/{print $2}' > sweep3.txt`

    Scans 10.0.5.2-50 for live hosts.
    Saves active IPs to sweep.txt.
    Uses grepable output (-oG -) and awk to extract IPs.