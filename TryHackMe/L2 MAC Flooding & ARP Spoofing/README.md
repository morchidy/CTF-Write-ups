# L2 MAC Flooding & ARP Spoofing - TryHackMe Write-up

## Overview

This lab explores two fundamental **Layer 2 network attacks**: MAC Flooding and ARP Spoofing. The goal is to understand how these attacks work, practice them in a controlled environment, and learn how they can be used to sniff or manipulate traffic between hosts on a local network.

- **Room Link:** [L2 MAC Flooding & ARP Spoofing](https://tryhackme.com/room/layer2)
- **Completion Time:** ~2 hours
- **Topics:** Layer 2 attacks, MAC flooding, ARP spoofing, Man-in-the-Middle (MITM), passive sniffing, packet manipulation with Ettercap

---

## Executive Summary

This report details a complete penetration testing engagement exploring Layer 2 network attacks, specifically **MAC Flooding** and **ARP Spoofing** techniques. The lab environment consists of a compromised host (`eve`) positioned on the same network segment as two target hosts (`alice` and `bob`). Through progressive attack methodologies, we demonstrate how Layer 2 vulnerabilities can be exploited to intercept, analyze, and manipulate network traffic, ultimately achieving full compromise of target systems.

---

## Lab Environment Architecture

![Network Architecture](screenshots/architecture.png)

The network topology features three primary hosts:

| Host | IP Address | Role |
|------|-----------|------|
| **alice** | `192.168.12.1` | Initial target client system |
| **bob** | `192.168.12.2` | Target server with web services |
| **eve** | `192.168.12.66` | Compromised attacker-controlled system |
| **Switch1** | — | Layer 2 switching device connecting all hosts |

The attacker accesses the network through a dual-homed `eve` host, with `eth1` connected to the target network segment (`192.168.12.0/24`).

---

## Phase 1: Network Reconnaissance

### Initial Access and Interface Enumeration

After establishing SSH access to the `eve` host using provided credentials, we first examine the network interface configuration:

![Interface Enumeration](screenshots/ip_a_s_eth1.png)

The `ip addr show eth1` command reveals:

- **IP Address:** `192.168.12.66`
- **Network CIDR:** `/24` (`192.168.12.0/24`)
- **MAC Address:** `b6:c0:fd:03:18:67`

This confirms our position within the target network with a `/24` subnet mask, providing 254 potential host addresses.

### Network Host Discovery

![Host Discovery](screenshots/hosts_discovery.png)

Using Nmap with a ping sweep (`-sn` flag), we identify live hosts:

```bash
nmap -sn 192.168.12.0/24
```

**Discovered Hosts:**

| Host | IP Address | MAC Address |
|------|-----------|-------------|
| alice | `192.168.12.1` | `00:50:79:66:68:00` |
| bob | `192.168.12.2` | `00:50:79:66:68:01` |
| eve | `192.168.12.66` | *(our current host)* |

The discovery confirms two additional hosts besides our compromised system, with `alice` having the lowest IP address (`192.168.12.1`).

---

## Phase 2: Passive Traffic Analysis

### Initial Traffic Capture

![tcpdump Capture](screenshots/tcpdump_-i_eth1.png)

Running `tcpdump` on the `eth1` interface reveals limited visibility:

```bash
tcpdump -i eth1
```

**Initial Observations:**
- Only ICMP traffic between `bob` (`192.168.12.2`) and `eve` (`192.168.12.66`) is visible
- Regular echo requests from Bob to Eve every 3 seconds
- No traffic between Alice and Bob is visible
- Data section size: **674 bytes** per ICMP packet

> This limited visibility occurs because network switches intelligently forward frames only to their intended destination ports, unlike hubs that broadcast to all ports.

### Protocol Analysis with Wireshark

![Wireshark Analysis](screenshots/wireshark.png)

After capturing traffic to a pcap file and analyzing in Wireshark:

```bash
tcpdump -A -i eth1 -w /tmp/tcpdump.pcap
scp admin@MACHINE_IP:/tmp/tcpdump.pcap .
wireshark tcpdump.pcap
```

The analysis confirms consistent ICMP traffic with 674-byte data sections, but reveals no inter-host communication between Alice and Bob due to switch isolation.

---

## Phase 3: Active Attack — MAC Flooding

### Switch CAM Table Exhaustion

To overcome switch isolation, we execute a MAC flooding attack using `macof`:

```bash
# Terminal 1: Capture traffic
tcpdump -A -i eth1 -w /tmp/tcpdump2.pcap

# Terminal 2: Flood switch CAM table
sudo macof -i eth1
```

> **Attack Mechanism:** `macof` generates thousands of frames with random source MAC addresses, overwhelming the switch's Content Addressable Memory (CAM) table. Once exhausted, many switches revert to "fail-open" hub mode, broadcasting all frames to every port.

### Post-Flooding Traffic Analysis

After 30 seconds of flooding, we transfer and analyze the capture:

![Post-Flooding Analysis](screenshots/tcpdump2.png)

**Critical Findings:**
- **Visible Alice→Bob Traffic:** ICMP packets from `192.168.12.1` to `192.168.12.2`
- **Data Section Size:** **1337 bytes** (significantly larger than Bob→Eve packets)
- **Successful Bypass:** Switch isolation defeated, inter-host traffic now visible

This demonstrates the fundamental weakness of unmanaged switches against CAM table exhaustion attacks, though such attacks are highly detectable in production environments.

---

## Phase 4: Targeted Attack — ARP Spoofing

### Initial ARP Poisoning Attempt

![Initial Ettercap](screenshots/ettercap1.png)

We attempt a more surgical attack using ARP cache poisoning:

```bash
ettercap -T -i eth1 -M arp
```

**Result:** Initial failure. The output shows ARP transactions but no successful MITM establishment. The target systems (Alice and Bob) employ ARP validation mechanisms that reject unsolicited ARP replies.

### Second Machine Reconnaissance

![Nmap Scan](screenshots/second_machine-nmap.png)

A new scenario presents different targets. We first enumerate available hosts and services:

```bash
nmap -sS -T4 192.168.12.10 192.168.12.20 -vv
```

**Findings:**

| Host | Port | Service |
|------|------|---------|
| alice (`192.168.12.10`) | `4444/tcp` | krb524 |
| bob (`192.168.12.20`) | `80/tcp` | HTTP |

### Web Service Investigation

![cURL Response](screenshots/curl_machine2.png)

Attempting direct access to Bob's web service:

```bash
curl -v http://192.168.12.20/
```

**Response:** HTTP `401 Unauthorized` with Basic Authentication required (`realm="Test"`). Without credentials, access is denied.

---

## Phase 5: Successful MITM with Credential Harvesting

### ARP Spoofing Execution

![Ettercap MITM](screenshots/ettercap_machine2_1.png)

With less secure target systems, ARP spoofing succeeds:

```bash
ettercap -T -i eth1 -M arp
```

> **Process:** Ettercap sends forged ARP replies to both Alice and Bob, convincing each that the attacker's MAC address corresponds to the other's IP address. All traffic between them now flows through Eve.

### Credential Interception

![Credential Capture](screenshots/ettercap_machine2_2.png)

With MITM established, Ettercap captures cleartext HTTP traffic:

**Intercepted HTTP Request:**

```
GET /test.txt HTTP/1.1
Host: www.server.bob
Authorization: Basic YWRtaW46czNjcjN0X1A0eno=
```

**Decoded Credentials:** `admin:s3cr3t_P4zz`

The Base64-encoded credentials decode to a username and password, demonstrating the critical vulnerability of Basic Authentication without TLS encryption.

### Validating Captured Credentials

![Credential Validation](screenshots/curl_machine2_.png)

Using the captured credentials to access the protected resource:

```bash
curl -u admin:s3cr3t_P4zz 192.168.12.20:80/test.txt -v
```

**Success:** HTTP `200 OK` response with content `"OK"`. The intercepted credentials provide valid authentication to Bob's web service.

---

## Phase 6: Active Packet Manipulation

### Preparing the Attack Filter

![Connection Received](screenshots/connection_recieved.png)

We create an Ettercap filter to manipulate specific traffic:

```c
if (ip.proto == TCP && tcp.src == 4444 && search(DATA.data, "whoami") ) {
    log(DATA.data, "/root/ettercap.log");
    replace("whoami", "<reverse_shell_payload>");
    msg("###### ETTERFILTER: substituted 'whoami' with reverse shell. ######\n");
}
```

After compiling the filter, we prepare a netcat listener and launch the attack:

```bash
etterfilter whoami.ecf -o whoami.ef
nc -nvlp 6666 &
ettercap -T -i eth1 -M arp -F whoami.ef
```

### Reverse Shell Execution

The filter detects Alice's `whoami` command sent to Bob's port `4444` service and replaces it with a reverse shell payload. This results in a connection back to our listener:

```
Connection received on 192.168.12.20 60806
```

### Post-Compromise Actions

![Flag Captured](screenshots/flag.png)

With shell access established, we perform post-exploitation enumeration:

```bash
whoami          # Returns: root
pwd             # Returns: /root
ls              # Shows: rev.go, root.txt, server.sh, www
cat root.txt    # Returns: THM{wh4t_an_ev1l_M!tM_u_R}
```

> **Flag:** `THM{wh4t_an_ev1l_M!tM_u_R}`

---

## Conclusion

This engagement demonstrates the significant risks posed by Layer 2 network attacks. From initial reconnaissance to full system compromise, we successfully:

1. **Identified** target hosts through network enumeration
2. **Bypassed** switch isolation through MAC flooding
3. **Established** persistent MITM position via ARP spoofing
4. **Intercepted** cleartext authentication credentials
5. **Manipulated** application traffic to execute arbitrary code
6. **Achieved** complete system compromise and flag capture

### Tools Used

- **Nmap** — Network discovery and service enumeration
- **tcpdump** — Packet capture and analysis
- **Wireshark** — Protocol analysis
- **macof** — MAC flooding / CAM table exhaustion
- **Ettercap** — ARP spoofing, MITM, and packet filtering
- **Netcat** — Reverse shell listener
- **cURL** — HTTP request testing

---

**Author:** Morchid Youssef
