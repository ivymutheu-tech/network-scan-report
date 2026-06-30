#  Network Scan Report using Nmap

##  Project Overview

This project demonstrates the use of **Nmap** on **Kali Linux** to perform basic network reconnaissance.

The objective was to learn how to:

- Verify Nmap installation
- Identify the local IP address
- Discover live hosts
- Scan TCP ports
- Detect running services
- Interpret Nmap scan results
- cybersecurity documentation

This project was completed as part of my cybersecurity learning journey while building hands-on practical skills.

---

# 🛠 Lab Environment

| Component | Details |
|-----------|---------|
| Operating System | Kali Linux |
| Virtualization | Oracle VirtualBox |
| Tool | Nmap 7.95 |
| Network | 192.168.180.0/24 |

---

# Objectives

- Learn the basics of Nmap
- Understand host discovery
- Perform TCP port scanning
- Learn the difference between open, closed and filtered ports
- Understand service version detection

---

# Commands Used

## Verify Nmap Installation

```bash
nmap --version
```

---

## Display IP Address

```bash
ip a
```

---

## Discover Live Hosts

```bash
nmap -sn 192.168.180.0/24
```

---

## Scan Target Host

```bash
nmap 192.168.180.3
```

---

## Detect Service Versions

```bash
nmap -sV 192.168.180.2
```

---

#  Findings

## Host Discovery

Three active hosts were identified.

| IP Address | Description |
|------------|-------------|
|192.168.180.1|Gateway|
|192.168.180.2|VirtualBox Network Adapter|
|192.168.180.3|Kali Linux|

---

## Port Scan

The Kali Linux machine responded successfully.

All 1000 scanned TCP ports were **closed**.

This indicates that no network services were actively listening.

---

## Service Detection

The VirtualBox adapter returned **filtered** ports.

Because no ports were open, Nmap could not identify any running services.

---

#  Key Concepts Learned

- Host Discovery
- TCP Port Scanning
- Service Enumeration
- Open vs Closed vs Filtered Ports
- Linux Networking
- Basic Reconnaissance
---

# 📷 Screenshots

Below are screenshots showing the different stages of the network scanning exercise.

### 1. Confirming Nmap Installation 

![Nmap Version](screenshots/01-nmap-version.png.png)

---This screenshot confirms that Nmap version 7.95 is successfully installed on Kali Linux.

### 2. Checking the Network Configuration

![IP Address](screenshots/02-ip-address.png.png)

Using the command:

ip a

I identified my virtual machine's IP address as:

192.168.180.3

which belongs to the network

192.168.180.0/24.

### 3. Discovering Live Hosts

![Ping Scan](screenshots/03-host-discovery.png.png)

Command used:

nmap -sn 192.168.180.0/24

Result:

Three hosts were discovered on the local network.

### 4. Scanning Open Ports

![Port Scan](screenshots/04-port-scan.png.png)

Command:

nmap 192.168.180.3

Result:

All TCP ports were closed, meaning no services were available to connect to.

### 5. Service Detection

![Service Scan](screenshots/05-service-detection.png.png)

Command:

nmap -sV 192.168.180.2

Result:

No services were detected because all ports were filtered.

#  Future Improvements

- OS Detection
- UDP Scanning
- NSE Scripts
- Vulnerability Detection
- Banner Grabbing
- Service Enumeration
- Network Mapping

---

#  Author

**Ivy Mutheu**

Cybersecurity Graduate

Aspiring SOC Analyst

Kenya 🇰🇪

Building practical cybersecurity skills one project at a time.

