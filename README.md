# Suricata IDS/IPS Lab

A three-VM VMware lab that compares passive detection with inline prevention. Suricata detected all three test scenarios. In IPS mode, it blocked ICMP echo requests and access to `/lab-test.txt` while the Nginx homepage continued to return `200 OK`.

**Stack** · VMware Workstation · Ubuntu Server 24.04 LTS · Kali Linux · Suricata 8.0.7 · iptables · Nginx

[Lab setup](docs/setup.md) · [Test evidence](evidence/README.md) · [Video demonstration (4:18)](https://drive.google.com/file/d/1qjLwQFIjsXjf7Ee0kYkrtIBrjaqbUiUm/view) · [Academic report (French PDF)](docs/report-fr.pdf)

## Network topology

![VMware topology with Kali on LAB-TEST, Suricata as the gateway, WEB on LAB-SERVERS, and a separate NAT management network](docs/topology.png)

Kali (`10.12.10.10`) and WEB (`10.12.20.10`) sit on different virtual LAN segments. Static routes send requests and replies through SURICATA-G12. Its test interfaces are `ens34` on `10.12.10.1/24` and `ens35` on `10.12.20.1/24`. The dashed links in the diagram represent the separate VMware NAT network used for administration.

## IDS and IPS configuration

| Mode | Packet handling | Lab rule actions |
| --- | --- | --- |
| **IDS** | Linux forwards traffic. Suricata observes packets on `ens34` using AF_PACKET. [IDS firewall profile](configs/suricata/etc/iptables/g12-ids.v4) | All three signatures use `alert`. [IDS rules](configs/suricata/etc/suricata/rules/local-ids.rules) |
| **IPS** | iptables sends traffic in both directions to NFQUEUE 0. Suricata inspects packets and returns a verdict to Linux. [IPS firewall profile](configs/suricata/etc/iptables/g12-ips.v4) | ICMP and the test HTTP resource use `drop`. The SYN signature uses `alert`. [IPS rules](configs/suricata/etc/suricata/rules/local-ips.rules) |

The [engine configuration](configs/suricata/etc/suricata/suricata.yaml) loads the ET Open rules alongside the lab signatures selected through `local.rules`. The final instance reported **53,260 loaded rules**, including the three local signatures.

## Verified results

| Scenario | IDS | IPS |
| --- | --- | --- |
| ICMP echo · SID `1000001` | 3 replies and 3 `allowed` alerts. [Client](evidence/ids/icmp-client.txt) · [EVE](evidence/ids/icmp-alerts.jsonl) | 0 replies and 3 `blocked` alerts. [Client](evidence/ips/icmp-client.txt) · [EVE](evidence/ips/icmp-alerts.jsonl) |
| HTTP `/lab-test.txt` · SID `1000002` | `200 OK` and an alert. [Client](evidence/ids/http-client.txt) · [EVE](evidence/ids/http-events.jsonl) | The test request timed out. The homepage returned `200 OK` before and after. [Client](evidence/ips/http-client.txt) · [EVE](evidence/ips/http-alerts.jsonl) |
| TCP SYN · SID `1000003` | 21 `allowed` alerts in the recorded run. [EVE](evidence/ids/syn-alerts.jsonl) | 21 `allowed` alerts in the recorded run, consistent with the `alert` action. [EVE](evidence/ips/syn-alerts.jsonl) |

After a gateway reboot, the [startup record](evidence/post-reboot/gateway-startup.txt) showed the IPS service active in NFQ mode. The [repeat HTTP test](evidence/post-reboot/http-client.txt) and [matching EVE events](evidence/post-reboot/http-events.jsonl) confirmed the same selective blocking.

## Video demonstration

**[Watch the IPS demonstration on Google Drive](https://drive.google.com/file/d/1qjLwQFIjsXjf7Ee0kYkrtIBrjaqbUiUm/view)** · 4:18 · French narration

We check that Suricata is running in NFQUEUE mode, then compare the results on Kali with the matching alerts in Suricata’s EVE log.

- **ICMP** — Suricata blocks all three pings while the Nginx homepage stays available.
- **HTTP** — The request for `/lab-test.txt` times out. The homepage returns `200 OK` before and after the test.
- **TCP SYN** — Suricata logs the scan and allows the traffic, as specified by the `alert` rule.

After rebooting the gateway, we verify that the IPS service starts automatically and repeat the HTTP test to confirm that selective blocking still works.

## Repository contents

| Location | Contents |
| --- | --- |
| [Lab documentation](docs/) | Topology, setup notes, and the original French report. |
| [Gateway configuration](configs/suricata/) | Network addressing, forwarding, firewall profiles, Suricata rules, and the [IPS systemd unit](configs/suricata/etc/systemd/system/suricata-g12-ips.service). |
| [Kali configuration](configs/kali/) | Test interface and static route to WEB. |
| [WEB configuration](configs/web/) | Network settings, Nginx site, homepage, and test resource. |
| [Recorded evidence](evidence/) | Client output and EVE records for IDS, IPS, and the reboot check. |

## Scope

The tests cover a single virtual gateway in an isolated lab with cleartext HTTP. The observations describe the recorded scenarios and rule set.

## Authors

**Oussama Nor** and **Abderrahmane Semmane** · Group 12, Subject 7  
Cybersecurity and Network Security · GSTR3 · ENSA Tétouan · 2026–2027
