# Help Desk Lab: Contoso Dental Office Network

## Summary
I built a simulated small-office network in Cisco Packet Tracer and acted
as its IT support technician. I logged, troubleshot, and resolved 6 tickets
in Jira Service Management, escalated a 7th, and wrote 3 knowledge base
articles for non-technical staff. This project shows my skills in network
troubleshooting, ticket documentation, and clear communication with users.

## Skills demonstrated
- Troubleshooting DHCP, DNS, IP addressing, wireless, and printer issues
- Command-line diagnostics: `ipconfig`, `ping`, `nslookup`, `show ip interface brief`
- Ticket handling: prioritization, internal notes, customer replies, escalation
- Writing user-friendly documentation

## Tools used
Cisco Packet Tracer · Jira Service Management (free plan) · GitHub · Snipping Tool

## The environment
A 15-person dental office with a router, switch, server (DNS and web),
4 PCs, a printer, and a wireless access point.

![Network diagram](network/Full Topology.png)

| Device | Address |
|---|---|
| Router | 192.168.10.1 |
| Server (DNS/Web) | 192.168.10.10 (static) |
| Printer | 192.168.10.20 (static) |
| PCs and phone | DHCP (192.168.10.21+) |

## Ticket log

| # | Issue | Priority | Root cause | Details |
|---|---|---|---|---|
| 1 | No network on one PC | Medium | Switch port shut down | [View](tickets/T1) |
| 2 | Whole office offline | Highest | Router interface shut down (DHCP unreachable) | [View](tickets/T2) |
| 3 | Intranet won't load | Medium | No DNS server set on PC | [View](tickets/T3) |
| 4 | Can't reach server/printer | Medium | Wrong subnet mask | [View](tickets/T4) |
| 5 | Printer not responding | Medium | Printer IP on wrong network | [View](tickets/T5) |
| 6 | Phone won't join Wi-Fi | Low | Wrong passphrase | [View](tickets/T6) |
| 7 | Router drops repeatedly | High | Escalated to tier 2 | [View](tickets/T7) |

### Featured ticket: [pick your favorite, probably #2 or #3]
**Report:** "[paste the user's words]"
**What I did:** [3-4 sentences on how you narrowed it down]
**Result:** [fix and how you verified it]

## Knowledge base
| Article | Related tickets |
|---|---|
| [KB-001: No network connection](knowledge-base/KB-001-no-network.md) | 1, 2, 4 |
| [KB-002: Website won't load](knowledge-base/KB-002-website-wont-load.md) | 3 |
| [KB-003: Connecting to office Wi-Fi](knowledge-base/KB-003-office-wifi.md) | 6 |

## What I learned
- [Something specific, e.g. "A 169.254 address means the PC can't reach DHCP, which told me where to look first."]
- [Something about communicating with users or escalating]
- [Something that went wrong and how you worked through it]

## What I'd do next
- Add VLANs to separate Reception and Billing
- Build a Windows Server with Active Directory (Hyper-V or VMware) and practice account tickets
- Add Linux command-line practice with WSL

*All names, addresses, and data in this project are fictional.*
