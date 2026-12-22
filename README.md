# TryHackMe-Man-in-the-Middle-Detection
My TryHackMe Man-in-the-Middle Detection lab documentation covering network security monitoring, traffic analysis, MITM attack indicators and investigation findings.
# TryHackMe - Man-in-the-Middle Detection

## Lab Information

- **Platform:** TryHackMe
- **Lab Name:** Man-in-the-Middle Detection
- **Original Author:** THM{0x416469747961204D6163686972616A75}
- **Category:** Network Security Monitoring



# Man-in-the-Middle Detection

**Cybersecurity Lab | Network Security**

## Introduction

A Man-in-the-Middle (MITM) attack is a cybersecurity
threat in which an unauthorized party interferes with
communication between two legitimate endpoints.

<img width="1100" height="159" alt="image" src="https://github.com/user-attachments/assets/37d1cc03-4cd7-4963-a649-ab0c1c04b70c" />

## Learning Objectives
<img width="848" height="646" alt="image" src="https://github.com/user-attachments/assets/4e7fcf92-cdec-4d96-92ea-5c638b7386ad" />



# Man-in-the-Middle Detection

**Cybersecurity Lab | Network Security | TryHackMe**

---

# Lab Access

Before moving forward, start the lab by clicking the **Start Machine** button.

The machine will start in split view and will take approximately two minutes to load.

If the machine is not visible, click the **Show Split View** button at the top of the task.

## Set Up Your Virtual Environment

To successfully complete this room, start the Target Machine and ensure you have the necessary tools and access.

### Important Note

The network traffic provided in the `mitm` folder on the Desktop will be used for investigation.

A complete log file named `mitm_attack.log`, containing the entire attack chain, is also available in the same folder.

The same logs are ingested into Splunk:

- URL: `http://MACHINE_IP:8000`
- Index: `network_logs`

**Answer:** No Answer Needed
<img width="893" height="610" alt="image" src="https://github.com/user-attachments/assets/bca8a210-fc70-4b1e-83c1-ce5bdc608be1" />

---

# Task 3: MITM Attack – An Overview

A Man-in-the-Middle (MITM) attack is a cyberattack where an attacker secretly intercepts and potentially alters communication between two parties, such as a user and a service, without their knowledge.

The attacker may eavesdrop to steal sensitive data like credentials and credit card information or inject malicious content.
<img width="1046" height="696" alt="image" src="https://github.com/user-attachments/assets/d06daf26-40fc-40a3-93b3-2461a4d0cc5c" />

## How MITM Attacks Work

MITM attacks generally involve two main steps:

### 1. Interception

The attacker inserts themselves into a communication stream, often by exploiting weaknesses in network protocols or techniques like ARP, DNS, or IP spoofing.

### 2. Manipulation / Decryption

The attacker tries to access or modify communication, decrypt encoded data, or inject harmful content.

## Common Types of MITM Attacks

- **Packet Sniffing:** Capturing unencrypted data packets exchanged over a network.
- **Session Hijacking:** Stealing and using session tokens to impersonate users.
- **SSL Stripping:** Downgrading HTTPS connections to insecure HTTP.
- **DNS Spoofing:** Redirecting legitimate website traffic to fraudulent domains.
- **IP Spoofing:** Crafting malicious IP packets that appear to come from trusted systems.
- **Rogue Wi-Fi Access Point:** Creating fake wireless networks to intercept traffic.

## Real-World Examples

MITM techniques have been associated with various security incidents, including interception of search traffic and malicious code injection by network intermediaries.

## MITM and Cyber Kill Chain

The Cyber Kill Chain is a framework that describes seven phases of an advanced cyber intrusion.

### Seven Phases

1. **Reconnaissance:** Gathering intelligence about the target.
2. **Weaponization:** Preparing an exploit and malicious payload.
3. **Delivery:** Transmitting the malicious package.
4. **Exploitation:** Triggering a vulnerability.
5. **Installation:** Installing malware or establishing persistence.
6. **Command & Control (C2):** Establishing communication with compromised systems.
7. **Actions on Objectives:** Executing the attacker's ultimate goals.

## Situating MITM Within the Cyber Kill Chain

### MITM as an Exploitation Technique

A MITM attack exploits weaknesses in network protocols such as ARP and DNS to intercept communication.

### MITM as an Installation Vector

Once an attacker establishes a MITM position, the intercepted communication channel may be abused to deliver malicious content.

Detecting an MITM attack is a critical finding because it provides an opportunity for the Security Operations Center (SOC) to intervene.

**Answer:** No Answer Needed

---

# Task 4: Detecting ARP Spoofing

Before investigating ARP spoofing attacks, it is essential to understand the ARP protocol and how attackers misuse it.

## What Is the ARP Protocol?

ARP (Address Resolution Protocol) maps IP addresses to MAC addresses in a local network.

When a device wants to send data to another IP, it asks:

`Who has this IP?`

The correct device replies with its MAC address.

## ARP Spoofing

In ARP spoofing, an attacker sends fake ARP replies to trick devices into associating the attacker's MAC address with a legitimate IP, usually the default gateway.

This allows the attacker to intercept, modify, or redirect traffic.

## Why ARP Spoofing Works

ARP has no built-in authentication.

An attacker may send fake ARP replies to victims and gateways.

Example:

```text
192.16.10.100 is at 02:fe:BB:cd:55:55
```

The attacker claims to be the gateway.

### Results

- The victim's ARP cache becomes poisoned.
- Traffic intended for the gateway may flow through the attacker.

## Indicators of the Attack

- **Duplicate MAC-to-IP Mappings:** Multiple MAC addresses claiming the same IP.
- **Unsolicited ARP Replies:** ARP replies without matching requests.
- **Abnormal ARP Traffic Volume:** Large numbers of ARP packets.
- **Unusual Traffic Routing:** Traffic redirected through an unexpected MAC.
- **Gateway Redirection Patterns:** Multiple MAC addresses claiming the gateway IP.
- **ARP Probe / Reply Loops:** Repeated ARP requests and responses.

## Network Traffic Analysis

Open the `network-traffic.pcap` file located inside the `mitm_traffic` folder on the Desktop.

Use Wireshark to investigate the ARP traffic.

### 1. Narrowing Down ARP Traffic

Wireshark Filter:

```text
arp
```

This displays ARP requests and replies.

### 2. ARP Requests

Wireshark Filter:

```text
arp.opcode == 1
```

This displays ARP requests captured from different hosts.

### 3. ARP Responses

Wireshark Filter:

```text
arp.opcode == 2
```

This displays ARP responses.

Legitimate replies typically correspond to recent ARP requests. Suspicious activity may include repeated unsolicited responses.

**Important Note:** Press `CTRL + ALT + 1` to fix the time displayed.

### 4. Gratuitous ARP Responses

Wireshark Filter:

```text
arp.isgratuitous
```

Repeated gratuitous ARP replies can indicate an attacker maintaining a poisoned ARP state.

### 5. ARP Traffic Associated With the Gateway

Gateway IP:

`192.168.10.1`

Legitimate Gateway MAC:

`02:aa:bb:cc:00:01`

Wireshark Filter:

```text
arp && arp.src.proto_ipv4 == 192.168.10.1 && eth.src == 02:aa:bb:cc:00:01
```

### 6. Investigating Gateway IP

```text
arp.opcode == 2 && arp.src.proto_ipv4 == 192.168.10.1
```

This filter displays ARP replies associated with the gateway IP.

### 7. Examining Gateway ARP Responses

```text
arp.opcode == 2 && _ws.col.info contains "192.168.10.1 is at"
```

This filter identifies ARP responses advertising the gateway IP address.

### 8. Examining the Suspicious MAC Address

```text
arp.opcode == 2 && arp.src.proto_ipv4 == 192.168.10.1 && eth.src == 02:fe:fe:fe:55:55
```

This filter isolates the suspicious MAC address.

### 9. Checking Duplicate IP-to-MAC Mappings

```text
arp.duplicate-address-detected || arp.duplicate-address-frame
```

This helps identify duplicate IP address claims.

## ARP Spoofing Investigation – Answers

| Question | Answer |
|---|---|
| How many ARP packets from the gateway MAC Address were observed? | **10** |
| What MAC address was used by the attacker to impersonate the gateway? | **02:fe:fe:fe:55:55** |
| How many Gratuitous ARP replies were observed for 192.168.10.1? | **2** |
| How many unique MAC addresses claimed the same IP (192.168.10.1)? | **2** |
| How many ARP spoofing packets were observed in total from the attacker? | **14** |

---

# Task 5: Unmasking DNS Spoofing

## DNS Protocol Simplified

DNS translates human-friendly website names into computer-friendly IP addresses.

For example, DNS translates a domain name such as `www.google.com` into an IP address.

## DNS Spoofing

DNS spoofing (or DNS cache poisoning) occurs when an attacker manipulates DNS responses and provides an incorrect IP address for a legitimate domain.

### How It Works

1. The victim tries to visit a legitimate website.
2. The attacker intercepts the DNS query.
3. The attacker sends a forged DNS response.
4. The victim receives an incorrect IP address.
5. The victim may connect to an attacker-controlled server.

## Indicators of DNS Spoofing

- Multiple DNS responses for the same query.
- DNS responses from unexpected sources.
- Suspiciously short TTL values.
- Unsolicited DNS responses.
<img width="889" height="344" alt="image" src="https://github.com/user-attachments/assets/5adce12d-20cb-435a-8d04-0c888a01d2c2" />

## Network Traffic Analysis

Open the same `network-traffic.pcap` file in Wireshark.

### 1. Narrowing Down DNS Traffic

```text
dns
```

This displays DNS requests and responses.

### 2. Filtering Legitimate DNS Traffic

The legitimate DNS server used in this investigation is:

`8.8.8.8`

Wireshark Filter:

```text
dns.flags.response == 1 && ip.src == 8.8.8.8
```

### 3. Examining DNS Responses

```text
dns.flags.response == 1
```

Look for responses originating from unexpected IP addresses.
<img width="1016" height="469" alt="image" src="https://github.com/user-attachments/assets/3b5c4103-32bb-4f77-8602-902d5d5d48d4" />


### 4. DNS Responses From the Legitimate Server

```text
dns.flags.response == 1 && ip.src == 8.8.8.8
```

### 5. DNS Requests for the Target Domain

Domain:

`corp-login.acme-corp.local`

Wireshark Filter:

```text
dns && dns.qry.name == "corp-login.acme-corp.local"
```

### 6. DNS Responses From the Legitimate Server

```text
dns.flags.response == 1 && ip.src == 8.8.8.8 && dns.qry.name == "corp-login.acme-corp.local"
```

### 7. DNS Responses From Other Servers
<img width="1007" height="577" alt="image" src="https://github.com/user-attachments/assets/6ba4ebe8-89e9-41ca-945d-764e0515558f" />

```text
dns.flags.response == 1 && ip.src != 8.8.8.8 && dns.qry.name == "corp-login.acme-corp.local"
```

This filter helps identify suspicious DNS responses originating from sources other than the legitimate DNS server.

## DNS Spoofing Analysis Summary

The investigation identified:

- ARP poisoning targeting the gateway `192.168.10.1`.
- Forged DNS responses for `corp-login.acme-corp.local`.
- Redirection of the victim to the attacker's IP address `192.168.10.55`.

## DNS Spoofing Investigation – Answers

| Question | Answer |
|---|---|
| How many DNS responses were observed for the domain corp-login.acme-corp.local? | **211** |
| What IP did the attacker's forged DNS response return for the domain? | **192.168.10.55** |
| How many DNS requests were observed from IPs other than 8.8.8.8? | **2** |

---

# Task 6: Spotting SSL Stripping in Action

SSL stripping is a Man-in-the-Middle technique in which an attacker intercepts and modifies traffic to remove or prevent TLS encryption between a client and a server.

This causes the client to communicate over HTTP instead of HTTPS.

The attacker may maintain an HTTPS connection with the legitimate server while relaying unencrypted HTTP traffic to the victim.

## How It Works

1. The victim initiates an HTTPS request.
2. The attacker intercepts the request.
3. The attacker connects to the website over HTTPS.
4. The attacker relays the response to the victim using HTTP.
5. Sensitive information may become exposed in plaintext.

## Indicators of SSL Stripping

- Initial HTTPS requests followed by HTTP communication.
- Unexpected HTTP redirects.
- Certificate validation errors.
- Missing expected TLS communication.

## Network Traffic Analysis

Open the same network traffic PCAP file in Wireshark.

### 1. Narrowing Down SSL Traffic

```text
tls || ssl
```
<img width="1024" height="467" alt="image" src="https://github.com/user-attachments/assets/64c6b1b4-cbc3-4025-8a95-1091263b7051" />

This filter displays traffic associated with SSL/TLS.

### 2. Examining TLS Traffic of the Server

```text
tls.handshake.type == 1 && tls.handshake.extensions_server_name == "corp-login.acme-corp.local"
```
<img width="1092" height="446" alt="image" src="https://github.com/user-attachments/assets/691dec02-756b-41d7-9a8b-c3f34790c837" />

This helps identify TLS Client Hello messages for the target domain.

### 3. Showing DNS Redirects Before Stripping

Attacker IP:

`192.168.10.55`

Wireshark Filter:

```text
dns.flags.response == 1 && ip.src == 192.168.10.55 && dns.qry.name == "corp-login.acme-corp.local"
```
<img width="1100" height="128" alt="image" src="https://github.com/user-attachments/assets/546c6214-a6d3-4242-a567-c2600fba68ca" />

This identifies DNS responses sent by the suspicious host.

### 4. Verifying HTTP Traffic

Victim IP:

`192.168.10.10`

Attacker IP:

`192.168.10.55`

Wireshark Filter:

```text
http && ip.src == 192.168.10.10 && ip.dst == 192.168.10.55
```

This displays HTTP traffic from the victim to the attacker.

### 5. Investigating POST Requests

Wireshark Filter:

```text
http.request.method == "POST" && http.host == "corp-login.acme-corp.local"
```

The investigation identified a plaintext POST request.

## SSL Stripping Investigation Summary

### Attack Timeline

**1. ARP Spoofing – Cache Poisoning**
<img width="1086" height="177" alt="image" src="https://github.com/user-attachments/assets/53e51d5e-2253-4a7a-9322-794038aac310" />

The attacker sends unsolicited ARP replies claiming the gateway IP.

**2. DNS Spoofing – Forged DNS Responses**

The victim requests the target domain, and the attacker provides a forged response pointing to:

`192.168.10.55`

**3. SSL Stripping – TLS Downgrade**

The victim communicates with the attacker over HTTP.

**4. Credential Exposure**

A plaintext POST request reveals sensitive login information.

## SSL Stripping Investigation – Answers

| Question | Answer |
|---|---|
| How many POST requests were observed for our domain corp-login.acme-corp.local? | **1** |
| What's the password of the victim found in the plaintext after successful SSL stripping attack? | **Secret123!** |

---

# Final Investigation Summary

The investigation demonstrates a multi-stage Man-in-the-Middle attack involving:

1. ARP Spoofing
2. DNS Spoofing
3. SSL Stripping
4. Plaintext Credential Exposure

These findings highlight the importance of secure network configurations, encrypted communication, DNS monitoring, and continuous network traffic analysis.

---

**Lab Topic:** Man-in-the-Middle Detection

**Tools Used:** Wireshark, Splunk

**Focus:** Network Security, Threat Detection, Incident Investigation

**Status:** Lab Investigation Completed
https://infosecwriteups.com/man-in-the-middle-detection-b38e3bc7f6ff

## Attribution

A huge credit to THM{0x416469747961204D6163686972616A75} for creating the original documentation featured in this repository!

I have completed this learning path myself and am sharing these materials here as evidence of my course completion and to track my personal learning journey.

Thanks for reading.
