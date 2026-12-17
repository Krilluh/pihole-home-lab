[README.md](https://github.com/user-attachments/files/36483754/README.md)
# Pi-hole DNS Filtering on a Raspberry Pi 4

Network-wide ad and tracker blocking for my home lab, using Pi-hole as a local DNS server.

> **Status:** in progress. Scan results, screenshots and troubleshooting notes will be added as I test.

## Goal

Filter unwanted domains for every device on my network and get hands-on practice with Linux, DNS, DHCP and network scanning.

## Hardware and software

- Raspberry Pi 4 in a 3D-printed case
- Network switch for a wired connection
- Raspberry Pi OS Lite
- Pi-hole
- Nmap

## Network diagram

```mermaid
flowchart LR
  Net((Internet)) --- R[Router]
  R --- S[Network switch]
  S --- P[Raspberry Pi 4<br>Pi-hole DNS]
  S --- PC[PC]
  S --- N[NAS]
```

## Setup plan

1. Flash Raspberry Pi OS Lite with Raspberry Pi Imager and enable SSH.
2. Reserve a fixed IP address for the Pi in the router's DHCP settings.
3. Update the system:
   ```bash
   sudo apt update && sudo apt full-upgrade -y
   ```
4. Install Pi-hole:
   ```bash
   curl -sSL https://install.pi-hole.net | bash
   ```
5. Set the web admin password:
   ```bash
   sudo pihole setpassword
   ```
6. Set the router's DHCP DNS server to the Pi's IP address.

## Verification plan

```bash
nslookup github.com <PI_IP>
nslookup doubleclick.net <PI_IP>
```

The first should resolve normally. A blocked domain typically returns `0.0.0.0`.

## Nmap scan plan

```bash
sudo nmap -sV <PI_IP>
```
