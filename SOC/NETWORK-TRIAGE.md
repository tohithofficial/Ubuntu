# Network Monitoring and Wireshark for SOC

## What to collect

- Firewall: source/destination IP and port, protocol, action, rule, bytes, timestamp.
- DNS: client, query, type, response, resolver, timestamp.
- Proxy/web gateway: user, host, URL/host, method, response, bytes, policy action.
- VPN: account, source, assigned address, MFA, session duration, device.
- IDS/IPS: signature, source/destination, direction, confidence, action, packet reference.
- DHCP: lease, MAC, hostname, assigned IP, time.

## Wireshark workflow

1. Open a capture supplied by your own lab or an authorized source.
2. Confirm the capture time range and interface context.
3. Identify conversations with **Statistics → Conversations**.
4. Review protocol distribution with **Statistics → Protocol Hierarchy**.
5. Filter by protocol or endpoint.
6. Follow a TCP stream only when authorized and appropriate.
7. Correlate packet timestamps with endpoint and firewall events.

Useful display filters:

| Filter | Purpose |
|---|---|
| `dns` | DNS packets |
| `http` | HTTP traffic |
| `tls` | TLS records |
| `tcp` | TCP packets |
| `udp` | UDP packets |
| `icmp` | ICMP traffic |
| `ip.addr == 10.0.0.117` | Packets involving a lab IP |
| `ip.src == 10.0.0.117` | Packets from a lab IP |
| `tcp.port == 443` | TCP port 443 |
| `dns.qry.name contains "example"` | DNS query name containing text |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Initial TCP SYN packets |

Display filters do not alter the capture. Capture filters use a different syntax.

## Questions to ask during analysis

- Which host initiated the connection?
- Was the connection accepted or rejected?
- Is the destination expected for the business function?
- Is the DNS response consistent with the subsequent connection?
- Is traffic encrypted? What metadata remains visible?
- Is the activity periodic, unusually large, or outside the host's baseline?
- Do endpoint logs identify the process responsible?

## Linux network commands

```bash
ip addr
ip route
ss -tulpen
ss -ant
resolvectl status
getent hosts example.com
curl -I https://example.com
```

Use these on systems you administer. Do not scan or capture other people's traffic without explicit authorization.
