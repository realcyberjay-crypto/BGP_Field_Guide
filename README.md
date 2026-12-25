# BGP Field Guide

Practical BGP for network engineers who don't want to read 1,000 pages. Each topic has its own topology, a short real-world story, Cisco IOS-XE configuration with the important lines highlighted, verification output, common mistakes and a quick self-check.

**Live:** https://realcyberjay-crypto.github.io/BGP_Field_Guide/

## Chapters
- **Start:** BGP basics (when you need it, TCP 179, eBGP vs iBGP, neighbour states and what "stuck" means, timers, attributes, communities, how prefixes are protected), best-path order
- **Attributes:** Local Preference — two sites (Atlanta / Dallas) with an interactive topology: no policy, LP 200 on ISP-A, per-prefix SaaS exception (LP 300), ISP-A failure; configs for both edges and the core, verification, mistakes and a quiz
- **Real-world scenarios:** Two edge routers, active / standby — interactive topology (normal, ISP link down, router failure, without the policy) with R1 / R2 / core configs
- **Coming next:** Weight, AS_PATH prepend, MED, Origin, communities, next-hop-self; one router with two ISPs, active / active, eBGP to a carrier, MPLS L3VPN, AWS / Azure / Google cloud interconnects, route reflectors, conditional default, IPsec VPN backup; securing BGP (RPKI, IRR, filters, max-prefix, MD5 / TCP-AO, GTSM); troubleshooting; config designer

Addresses and AS numbers are documentation ranges (RFC 5737 / RFC 5398). Single HTML file, works offline.

Part of **CyberJay Field Notes**.
