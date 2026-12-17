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
4 PCs, a printer, a wireless access point, and a phone.

![Network diagram](Network/Full Topology.png)

| Device | Address |
|---|---|
| Router | 192.168.10.1 |
| Server (DNS/Web) | 192.168.10.10 (static) |
| Printer | 192.168.10.20 (static) |
| PCs and phone | DHCP (192.168.10.21+) |

Files: [IP plan screenshot](Network/Server IP Configuration.png) ·
[Working network (.pkt)](HelpDeskLab/Network/contoso-office-working.pkt) ·
[Lab with tickets (.pkt)](HelpDeskLab/Network/contoso-tickets.pkt)

*The .pkt files open in Cisco Packet Tracer.*

## Ticket queue
![Jira queue showing all 7 tickets](HelpDeskLab/Tickets/Ticket-List.png)

## Ticket log

| # | Issue | Priority | Root cause |
|---|---|---|---|
| 1 | No network on one PC | Medium | Switch port shut down |
| 2 | Whole office offline | Highest | Router interface shut down (DHCP unreachable) |
| 3 | Intranet won't load | Medium | No DNS server set on PC |
| 4 | Can't reach server/printer | Medium | Wrong subnet mask |
| 5 | Printer not responding | Medium | Printer IP on wrong network |
| 6 | Phone won't join Wi-Fi | Low | Wrong Wi-Fi passphrase |
| 7 | Router drops repeatedly | High | Escalated to tier 2 |

### Evidence for each ticket

| # | Symptom | Diagnosis | Fix | Jira ticket |
|---|---|---|---|---|
| 1 | [Screenshot](HelpDeskLab/Tickets/T1/T1-Symptom.png) | [Screenshot](HelpDeskLab/Tickets/T1/T1-Diagnosis.png) | [Screenshot](HelpDeskLab/Tickets/T1/T1-Fixed.png) | 
| 2 | [Screenshot](HelpDeskLab/Tickets/T2/T2-Symptom.png) | [Screenshot](HelpDeskLab/Tickets/T2/T2-Diagnosis.png) | [Screenshot](HelpDeskLab/Tickets/T2/T2-Fixed.png) | 
| 3 | [Screenshot](HelpDeskLab/Tickets/T3/T3-Symptom.png) | [Screenshot](HelpDeskLab/Tickets/T3/T3-Diagnosis.png) | [Screenshot](HelpDeskLab/Tickets/T3/T3-Fixed.png) | 
| 4 | [Screenshot](HelpDeskLab/Tickets/T4/T4-Symptom.png) | [Screenshot](HelpDeskLab/Tickets/T4/T4-Diagnosis.png) | [Screenshot](HelpDeskLab/Tickets/T4/T4-Fixed.png) | 
| 5 | [Screenshot](HelpDeskLab/Tickets/T5/T5-Symptom.png) | [Screenshot](HelpDeskLab/Tickets/T5/T5-Diagnosis.png) | [Screenshot](HelpDeskLab/Tickets/T5/T5-Fixed.png) | 
| 6 | [Screenshot](HelpDeskLab/Tickets/T6/T6-Symptom.png) | [Screenshot](HelpDeskLab/Tickets/T6/T6-Diagnosis.png) | [Screenshot](HelpDeskLab/Tickets/T6/T6-Fixed.png) | 
| 7 | [Evidence](HelpDeskLab/Tickets/T7/T7-Evidence.png) | n/a (escalated) | n/a (escalated) | 

### Featured ticket: #2, whole office offline
**Report:** "All of our computers lost the network at the same time.
Nobody can work right now."

**What I did:** I confirmed the problem hit more than one PC, so it wasn't
a single-computer issue. `ipconfig` showed a 169.254.x.x address, which
means a PC can't reach a DHCP server. I checked the router and found its
LAN interface was administratively down.

**Result:** I re-enabled the interface, renewed the IP address on two PCs,
and confirmed they got 192.168.10.x addresses and could load the intranet.

Screenshots: [Symptom](HelpDeskLab/Tickets/T2/T2-symptom.png) ·
[Diagnosis](HelpDeskLab/Tickets/T2/T2-diagnosis.png) ·
[Fix](HelpDeskLab/Tickets/T2/T2-fixed.png)

## Knowledge base

| Article | Related tickets |
|---|---|
| [KB-001: No network connection](HelpDeskLab/KnowledgeBase/KB-001-no-network.md) | 1, 2, 4 |
| [KB-002: Website won't load](HelpDeskLab/KnowledgeBase/KB-002-website-wont-load.md) | 3 |
| [KB-003: Connecting to office Wi-Fi](HelpDeskLab/KnowledgeBase/KB-003-office-wifi.md) | 6 |

## What I learned
- A 169.254 address means a PC can't reach DHCP, which tells me to check
  the router and network path before the PC itself.
- Pinging by IP and then by name quickly separates a connectivity problem
  from a DNS problem.
- [Add one about something that went wrong and how you worked through it.]
- [Add one about writing for non-technical users or knowing when to escalate.]

## What I'd do next
- Add VLANs to separate Reception and Billing
- Build a Windows Server with Active Directory and practice account tickets
- Add Linux command-line practice with WSL

*All names, addresses, and data in this project are fictional.*
