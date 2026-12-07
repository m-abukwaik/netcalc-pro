# NetCalc Pro

A browser-based IPv4 toolkit for network engineers: one HTML file, no dependencies, works offline.

🔗 **Live demo:** https://m-abukwaik.github.io/netcalc-pro/

## Tools
| Tool | What it does |
|---|---|
| **Subnet Calculator** | Network, broadcast, mask, wildcard, usable range, host count, class, private/public, binary view |
| **VLSM Planner** | Allocates subnets largest-first from an address block, with no overlap and a usage summary |
| **Subnet Splitter** | Splits a network into N equal subnets or by a new prefix |
| **ACL Generator** | Builds one rule for **Cisco IOS** (extended ACL with wildcards) and **MikroTik RouterOS** |
| **CIDR Reference** | /8–/32 with mask, wildcard and host counts |

## Use it
- **Online:** open the live demo
- **Offline:** download `index.html` and open it in any browser

## Examples
| Input | Result |
|---|---|
| `192.168.10.25/24` | Network `192.168.10.0`, broadcast `192.168.10.255`, 254 hosts |
| VLSM `10.10.0.0/22`: 200, 100, 50, 20, 10 hosts | `/24`, `/25`, `/26`, `/27`, `/28` allocated in order |
| ACL: permit tcp `10.10.20.0/24` → `10.10.30.10` port 443 | `permit tcp 10.10.20.0 0.0.0.255 host 10.10.30.10 eq 443` |

## Notes
- IPv4 only
- Everything runs locally in your browser. No data is sent anywhere.

## Author
**Mohammed ABUKWAIK**: IT Infrastructure & Operations Manager
[LinkedIn](https://www.linkedin.com/in/m-abukwaik)
