---
title: "Network"
date: 2024-08-17T14:24:30+03:00
draft: false
description: "Discover the world of computer networks through our concise notes. From fundamentals to advanced topics, get valuable insights on network optimization, troubleshooting, and security."
aliases:
  - /networks/network/
---

{{< toc >}}

## IPv4

### Special Addresses

- [RFC 950](https://www.ietf.org/rfc/rfc950.txt) — Internet standard subnetting procedure
- [RFC 943](https://www.ietf.org/rfc/rfc943.txt) — Assigned numbers
- [RFC 1878](https://www.ietf.org/rfc/rfc1878.txt) — Variable length subnet table

### Address and mask

- IPv4 address = 4 byte = 32 bit
- Network mask = 4 byte = 32 bit
- 255.255.255.0 = /24 (the sum of the units in the binary system)

| 1st Octet | 2nd Octet | 3rd Octet | 4th Octet |
| :-------: | :-------: | :-------: | :-------: |
| 192       | 168       | 0         | 0         |
| 255       | 255       | 255       | 0         |
| 1 byte    | 1 byte    | 1 byte    | 1 byte    |
| 11000000  | 10101000  | 00000000  | 00000000  |
| 11111111  | 11111111  | 11111111  | 00000000  |

### Subnet example

- Network: `192.168.0.0` = `11000000.10101000.00000000.00000000`
- Start host: `192.168.0.1` = `11000000.10101000.00000000.00000001`
- End host: `192.168.0.254` = `11000000.10101000.00000000.11111110`
- Broadcast: `192.168.0.255` = `11000000.10101000.00000000.11111111`

### Calculating the number of hosts by mask

```text
2^(32 - <subnet mask>)
```

## IPv6

- IPv6 address = 16 byte = 128 bit
- 8 groups (hexctets) of 2 bytes, separated by colons
- Leading zeros in a group and a single run of zero groups can be compressed: `2001:0db8:1234:0000:0000:0000:0000:0000` = `2001:db8:1234::`

| 1st Hexctet | 2nd Hexctet | 3rd Hexctet | 4th Hexctet | 5th Hexctet | 6th Hexctet | 7th Hexctet | 8th Hexctet |
| :---------: | :---------: | :---------: | :---------: | :---------: | :---------: | :---------: | :---------: |
| 2001        | 0db8        | 1234        | 0000        | 0000        | 0000        | 0000        | 0000        |
| 2 byte      | 2 byte      | 2 byte      | 2 byte      | 2 byte      | 2 byte      | 2 byte      | 2 byte      |

## MAC

- MAC address = 6 byte = 48 bit
- Written as 6 hexadecimal octets: `00:1A:2B:3C:4D:5E`
- First 3 octets (OUI) identify the vendor, last 3 octets identify the interface

## Name resolution protocols

### DNS

Domain Name System — hierarchical name resolution over UDP/TCP port 53.

```bash
dig example.com
dig +short example.com
nslookup example.com
```

### LLMNR

Link-Local Multicast Name Resolution (Windows) — multicast name resolution within a local segment when DNS fails.

```bash
# UDP port 5355, multicast 224.0.0.252 (IPv4) / ff02::1:3 (IPv6)
ss -ulpn | grep 5355
```

### mDNS

Multicast DNS (Apple Bonjour, Avahi, systemd-resolved) — name resolution without a central server.

```bash
# UDP port 5353, multicast 224.0.0.251 (IPv4) / ff02::fb (IPv6)
ss -ulpn | grep 5353
avahi-browse -art
```

### NBT-NS

NetBIOS Name Service — legacy Windows name resolution for NetBIOS names over UDP port 137.

```bash
# UDP port 137
ss -ulpn | grep 137
nmblookup -A <ip_address>
```
