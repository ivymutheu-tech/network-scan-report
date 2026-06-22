# network-scan-report
Network scanning and service enumeration project using Nmap.
# Network Scan Report

## Objective

To identify active hosts, open ports, and running services within a target environment using Nmap.

## Tools Used

- Kali Linux
- Nmap

## Scan Performed

```bash
nmap -sV target-ip
```

## Findings

| Port | Service |
|--------|---------|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |

## Recommendations

- Disable unused services
- Use strong passwords
- Keep systems updated

## Skills Demonstrated

- Reconnaissance
- Service Enumeration
- Network Analysis
```
