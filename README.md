# Home Network DNS Security Lab

A Raspberry Pi 4 home-lab project using Pi-hole and Unbound for network DNS filtering, with separate Mullvad VPN protection on a Windows PC.

> **Project status:** Operational and validated  
> **Platform:** Raspberry Pi OS Lite 64-bit · Pi-hole v6.6 · Unbound

## Overview

This project started as a way to learn and improve practical home-network administration. I deployed a dedicated Raspberry Pi DNS server, configured router DNS forwarding, added trusted filtering sources, integrated a local recursive resolver, and validated DNS behavior over IPv4 and IPv6.

The project also includes scheduled maintenance checks and mobile monitoring.

## Architecture

### Home-network DNS path

Home-network clients send DNS requests through the eero router to Pi-hole. Pi-hole filters requests against its gravity database and forwards permitted queries to Unbound running locally on the Raspberry Pi.

```mermaid
flowchart TD
    A["Home network clients"] --> B["eero 7 router"]
    B --> C["Raspberry Pi 4<br/>Pi-hole DNS filtering"]
    C --> D["Unbound<br/>127.0.0.1:5335"]
    D --> E["Recursive DNS resolution"]

    F["iPhone"] -. "Pi-hole Monitor" .-> C
    G["Windows PC"] --> H["Mullvad VPN"]
    H --> I["Mullvad DNS content filtering"]
```

**VPN note:** The Windows PC automatically connects to Mullvad at startup. Local network sharing is enabled, along with Mullvad's ad, tracker, and malware DNS content blockers. While Mullvad is connected, Windows DNS may use Mullvad rather than Pi-hole. Other home devices continue using Pi-hole through the router.

## Hardware and software

| Component | Role |
|---|---|
| Raspberry Pi 4 | Dedicated DNS server |
| Raspberry Pi OS Lite 64-bit | Operating system |
| Pi-hole v6.6 | DNS filtering |
| Unbound | Local recursive DNS resolver |
| eero 7 | Router and DHCP server |
| Mullvad VPN | Windows PC VPN and DNS content filtering |
| Pi-hole Monitor (iPhone) | Mobile monitoring |
| cron | Scheduled maintenance |

## Pi-hole configuration

- Raspberry Pi connected by Ethernet to the main home-network switch.
- Stable LAN address configured for the Pi.
- Router DNS configured to forward home-network DNS requests to Pi-hole.
- Pi-hole FTL listens on port 53 over UDP and TCP, IPv4 and IPv6.
- Query logging enabled.
- Blocking enabled.

### Active blocklists

| Source | Purpose |
|---|---|
| StevenBlack Unified | General ad and tracker domain filtering |
| HaGeZi Multi PRO | Broader ad, tracker, and unwanted-domain filtering |
| HaGeZi Threat Intelligence Feeds (TIF) | Threat-focused domain filtering |

### Gravity database result

Latest successful Gravity update reported:

- **1,162,255 total gravity entries**
- **1,124,289 unique domains**

These are database entries available for filtering. They are **not** the number of queries blocked or the number of unique domains actually visited.

## Unbound recursive DNS

Unbound runs locally on the Raspberry Pi and is configured as Pi-hole's upstream resolver.

- Listen address: `127.0.0.1`
- Port: `5335`
- Pi-hole upstream: `127.0.0.1#5335`
- Service enabled at boot.
- DNS resolution and DNSSEC test domains were checked.

## Mullvad VPN integration

On the Windows PC:

- Automatic VPN connection at Windows startup.
- Local network sharing enabled.
- Mullvad DNS content blockers enabled for ads, trackers, and malware.

Mullvad and Pi-hole are separate layers. When the VPN is connected, Windows may use Mullvad DNS, while the rest of the home network continues to use Pi-hole.

## Validation

### Test a blocked advertising domain

Run from Windows PowerShell:

```powershell
nslookup doubleclick.net <PIHOLE_LAN_IP>
```

Observed result: `0.0.0.0` and `::`, indicating the domain was blocked.

### Test normal DNS resolution

```powershell
nslookup google.com <PIHOLE_LAN_IP>
```

Observed result: Google returned normal IPv4 and IPv6 addresses.

### Check Pi-hole service health

```bash
sudo pihole status
```

Verified:
- FTL listening on port 53.
- UDP and TCP listeners active over IPv4.
- UDP and TCP listeners active over IPv6.
- Pi-hole blocking enabled.

## Automated maintenance

Root cron jobs are configured as follows:

| Schedule | Task |
|---|---|
| Every Monday at 8:00 AM | Refresh Pi-hole Gravity |
| First day of each month at 9:00 AM | Check Pi-hole updates |
| First day of each month at 9:05 AM | Refresh apt package metadata, list available OS updates, and check Unbound enabled/active state |

The update checks do not automatically install Pi-hole or operating-system updates.

Inspect the maintenance log:

```bash
sudo cat /var/log/pihole-maintenance.log
```

Check cron:

```bash
sudo systemctl status cron --no-pager
```

A Pi-hole Teleporter backup is created manually after significant configuration changes.

## Mobile monitoring

The Pi-hole Monitor app on iPhone is connected to the local Pi-hole service for convenient visibility into DNS activity while on the home network.

## Skills demonstrated

- Raspberry Pi deployment and Linux administration
- DNS architecture and troubleshooting
- IPv4 and IPv6 networking
- Recursive DNS and DNSSEC validation
- Router DNS forwarding
- DNS filtering and threat-intelligence blocklists
- VPN configuration and local network access
- cron scheduling and service monitoring
- Command-line testing and technical documentation

## Security notes

- Do not publish passwords, API tokens, router credentials, or private network details.
- Keep the Pi-hole administration interface restricted to the trusted local network.
- Review Pi-hole's Query Log if a legitimate website or application stops working.
- Maintain a Teleporter backup after important configuration changes.
- Review software updates before installing them.
- Avoid adding excessive overlapping blocklists.

## Outcome

Successfully deployed and validated a home-network DNS filtering solution with Pi-hole and Unbound, added general and threat-focused blocklists, integrated separate Mullvad protection for a Windows PC, enabled iPhone monitoring, and automated recurring maintenance checks.

This is a personal home-lab project for practical learning and demonstration of networking and IT administration skills.
