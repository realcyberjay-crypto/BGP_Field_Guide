# BGP Field Guide

Practical BGP for network engineers who don't want to read 1,000 pages. Each topic has its own topology, a short real-world story, Cisco IOS-XE configuration with the important lines highlighted, verification output, common mistakes and a quick self-check.

**Live:** https://realcyberjay-crypto.github.io/BGP_Field_Guide/

## Chapters
Every chapter has its own animated, clickable topology: pick a situation (normal, link down, router down, misconfiguration…) and click any device to see its `show ip bgp` table at that moment. Then Cisco IOS-XE config with the key lines highlighted, verification output, common mistakes, a quick-reference table and a short quiz.

- **Start:** BGP basics (how routes move: eBGP, iBGP, split-horizon, advertising your prefix) · best-path order (which step decides, shown live)
- **Attributes:** Weight · Local Preference · AS_PATH prepend · MED · Origin · Communities (backup community, RTBH blackholing, internal tagging) · Next-hop-self
- **Real-world scenarios:** Two edge routers active / standby · One router, two ISPs · Active / active load sharing · eBGP to a carrier (static vs BGP, BFD, LTE backup) · MPLS L3VPN branches (as-override, allowas-in, AS per site) · Cloud: AWS Direct Connect with Azure / Google comparison · Route reflectors vs full mesh · Conditional default route · IPsec VPN backup to MPLS
- **Advanced:** Convergence & timers (BFD, fast-external-fallover, graceful restart) · Confederations · Add-path (BGP PIC) · BGP with VRFs (route-target leaking) · Data-centre leaf-spine eBGP (NX-OS, ECMP)
- **Other vendors:** the one-router / two-ISP design on FortiGate (FortiOS CLI), Palo Alto (GUI + CLI) and Check Point (Gaia clish), with Cisco-to-vendor command tables and verify commands
- **Securing BGP:** RPKI / ROA, IRR, hijacks and leaks, bogon and outbound filters, max-prefix, MD5, GTSM, control-plane ACL
- **Troubleshooting:** Idle, Active, NOTIFICATION codes, 0 prefixes, route present but not used — with the commands to run
- **Config designer:** enter your AS, peers and prefixes; a live topology and a complete Cisco config update as you type (passwords are placeholders, nothing leaves the browser)

Addresses and AS numbers are documentation ranges (RFC 5737 / RFC 5398). Single HTML file, works offline.

Part of **CyberJay Field Notes**.
