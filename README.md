# AmneziaWG 2.0 VPN Configs

Split-tunnel routing for bypassing blocked services in Russia (2026).

## Server Info
- **IP:** `31.58.58.133`
- **Port:** `51820/UDP`
- **Protocol:** AmneziaWG 2.0
- **Public Key:** `PLgGwF9qY1O7N/QvjMAWii7EORF7P0ROx5GCcyJB+0o=`

## Obfuscation Parameters
| Parameter | Value |
|-----------|-------|
| Jc | 8 | Jmin | 57 | Jmax | 222 |
| S1 | 98 | S2 | 95 | S3 | 19 | S4 | 4 |
| H1 | 100000-800000 | H2 | 1000000-8000000 | H3 | 10000000-80000000 | H4 | 100000000-800000000 |
| I1 | \<r 133\> |

## Split Tunnel - Only Blocked Services
Only these go through VPN. Everything else goes directly.

- **YouTube/Google:** 142.250.0.0/15, 216.239.32.0/19, 172.217.0.0/16, 172.253.0.0/16, 74.125.0.0/16
- **Discord/Cloudflare:** 162.159.0.0/16, 104.16.0.0/13, 104.24.0.0/14, 104.28.0.0/16
- **Instagram/Facebook:** 157.240.0.0/16, 31.13.64.0/18
- **Twitter/X:** 104.244.42.0/24, 199.59.148.0/22, 151.101.0.0/16, 199.232.0.0/16
- **Telegram:** 149.154.160.0/20, 91.108.4.0/22
- **DNS:** 8.8.8.8/32, 1.1.1.1/32

## How to Connect
1. Install **AmneziaVPN** ≥ 4.8.12.7 from [GitHub Releases](https://github.com/amnezia-vpn/amnezia-client/releases/latest)
2. Import `.conf` file from `configs/`
3. In settings: **Allow LAN traffic → ON**

## Server Management
```bash
sudo bash /root/awg/manage_amneziawg.sh add name --expires=30d  # add
sudo bash /root/awg/manage_amneziawg.sh list -v                   # list
sudo bash /root/awg/manage_amneziawg.sh stats                     # stats
sudo bash /root/awg/manage_amneziawg.sh remove name               # remove
```
