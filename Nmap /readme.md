[README (3).md](https://github.com/user-attachments/files/36886316/README.3.md)

# 🔍 Nmap Practicals

Scans I practised in my own lab.

- **Target:** `<target-ip>`
- **Network:** `<network>/24`
- **Note:** SYN, FIN/NULL/Xmas, OS detection, fragmentation, decoy and spoofing options need `sudo`.

## 1. Basic Port Scans

| Command | Purpose |
|---------|---------|
| `nmap <target-ip> -sT -p 1-65535 -v` | TCP connect scan of all ports, verbose output |
| `sudo nmap <target-ip> -sS -p 1-65535 -v` | SYN (half-open) scan of all ports |
| `nmap <target-ip> -p- -Pn` | All ports, skipping host discovery (no ping) |
| `nmap <target-ip> -F -v` | Fast scan of the 100 most common TCP ports |

## 2. Service, OS and Script Detection

| Command | Purpose |
|---------|---------|
| `nmap <target-ip> -sT -p 80 -sV` | Service and version detection |
| `sudo nmap <target-ip> -sT -p 80 -sV -O` | Version and OS detection |
| `sudo nmap <target-ip> -sT -p 80 -sC -sV -O` | Adds the default NSE scripts |
| `nmap <target-ip> -p 21 --script="ftp*"` | Runs FTP scripts (some are intrusive, such as brute force) |
| `sudo nmap <target-ip> -A` | Aggressive scan: OS, version, default scripts, traceroute |

## 3. Saving Reports

```bash
nmap <target-ip> -sT -p 80 -sC -oX netscan.xml   # save results as XML
xsltproc netscan.xml -o netscan.html                # convert XML to HTML
```

## 4. Host Discovery

| Command | Purpose |
|---------|---------|
| `nmap <target-ip> -sn -v` | Checks whether the host is up, without a port scan |
| `nmap <network>/24 --randomize-hosts -p 1-1000` | Scans hosts in random order to make the pattern less obvious |

## 5. TCP Flag Scans

| Command | Purpose |
|---------|---------|
| `sudo nmap <target-ip> -sN -v` | NULL scan (no flags set) |
| `sudo nmap <target-ip> -sX -v` | Xmas scan (FIN, PSH, URG flags) |

A closed port replies with RST. No reply means **open or filtered**. Windows usually sends RST for every port, so these scans are unreliable against it.

## 6. Firewall / IDS Evasion

| Command | Purpose |
|---------|---------|
| `sudo nmap <target-ip> -f -v` | Fragments packets |
| `sudo nmap <target-ip> --mtu 24` | Custom fragment size (multiple of 8) |
| `sudo nmap <target-ip> --data-length 24` | Appends random data to packets |
| `sudo nmap <target-ip> -D RND:10` | Hides the real IP among 10 random decoys |
| `sudo nmap -S <spoofed-ip> -e <interface> -Pn <target-ip>` | Spoofs the source IP. Replies go to the spoofed IP, so results are usually not visible |
| `sudo nmap --spoof-mac Apple <target-ip>` | Spoofs the MAC address (local network only) |
| `sudo nmap --source-port 53 <target-ip> -v` | Uses source port 53 to test weak firewall rules that trust DNS |

Modern firewalls and IDS can often detect these techniques.

## 7. Packet Size Testing with Ping

| Command | Purpose |
|---------|---------|
| `ping <target-ip> -s 1200` | Sends a 1200-byte payload |
| `ping <target-ip> -M do -s 1200` | Sets "Don't Fragment", useful for finding the path MTU |

On a 1500 MTU network, the largest unfragmented payload is **1472 bytes** (1500 − 20 IP − 8 ICMP).


## ⚠️ Disclaimer

For educational purposes only. Run these commands only on systems you own or have permission to test.

