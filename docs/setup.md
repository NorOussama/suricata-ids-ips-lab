# Lab setup

[Project overview](../README.md) · [Topology](topology.png) · [Original report (French PDF)](report-fr.pdf)

The lab uses three VMware Workstation VMs. The gateway and WEB run Ubuntu Server 24.04 LTS. The gateway uses Suricata 8.0.7 and iptables with netfilter-persistent. WEB serves the test site through Nginx. Kali is the test client.

## Virtual networks

| VM | Interface | Segment | Address or role |
| --- | --- | --- | --- |
| Kali | `eth1` | LAB-TEST | `10.12.10.10/24` |
| Suricata | `ens34` | LAB-TEST | `10.12.10.1/24` |
| Suricata | `ens35` | LAB-SERVERS | `10.12.20.1/24` |
| WEB | `ens37` | LAB-SERVERS | `10.12.20.10/24` |

An additional NAT adapter on each VM provides management access. The addresses shown for the NAT network in the topology are from the recorded lab. The two test segments are VMware LAN segments.

## Configuration order

1. **Connect the test interfaces.** Apply the [gateway Netplan configuration](../configs/suricata/etc/netplan/60-g12-lab.yaml), [Kali interface and route](../configs/kali/etc/network/interfaces.d/g12-lab), and [WEB interface and return route](../configs/web/etc/netplan/60-g12-lab.yaml). Match the interface names to the NICs on each VM. Apply the [IPv4 forwarding setting](../configs/suricata/etc/sysctl.d/99-g12-routing.conf) on the gateway.
2. **Configure WEB.** Place the [homepage](../configs/web/var/www/g12/index.html) and [test file](../configs/web/var/www/g12/lab-test.txt) in `/var/www/g12`. Enable the [Nginx lab site configuration](../configs/web/etc/nginx/sites-available/g12-lab). Confirm that WEB serves both paths from its test IP.
3. **Set up Suricata.** Apply the [YAML configuration](../configs/suricata/etc/suricata/suricata.yaml) and matching [configuration files](../configs/suricata/etc/suricata/). Obtain ET Open with Suricata Update. The archived YAML expects the resulting rule set under `/var/lib/suricata/rules/suricata.rules`. Copy the chosen lab profile to `/etc/suricata/rules/local.rules` and validate the configuration before activation.
4. **Select IDS or IPS.** Pair the rule and firewall profiles shown below. The IDS deployment uses the packaged `suricata.service` with AF_PACKET. IPS uses the [custom IPS service](../configs/suricata/etc/systemd/system/suricata-g12-ips.service) and the [tmpfiles configuration](../configs/suricata/etc/tmpfiles.d/g12-suricata.conf) for its runtime directory. For IPS, create the service log directory with permissions for the Suricata account, confirm the listener on queue 0, and then activate the IPS forwarding profile.

| Mode | Copy to `local.rules` | Gateway forwarding profile | Expected capture mode |
| --- | --- | --- | --- |
| IDS | [local-ids.rules](../configs/suricata/etc/suricata/rules/local-ids.rules) | [g12-ids.v4](../configs/suricata/etc/iptables/g12-ids.v4) | `AF_PACKET_DEV` |
| IPS | [local-ips.rules](../configs/suricata/etc/suricata/rules/local-ips.rules) | [g12-ips.v4](../configs/suricata/etc/iptables/g12-ips.v4) | `NFQ` |

## Validation

- Use `suricata -T --init-errors-fatal -c /etc/suricata/suricata.yaml` to validate the configuration and rule set.
- On the gateway, use `suricatasc -c capture-mode` to confirm the running mode and `iptables -S FORWARD` to inspect the forwarding policy.
- From Kali, request the homepage and `/lab-test.txt` at `10.12.20.10`. In IDS, both should return `200 OK`, with an alert for the test file. In IPS, the homepage should return `200 OK`, and the test file request should expire with a matching `blocked` alert.
- For reboot persistence, enable the IPS unit and save the final firewall profile with netfilter-persistent. After reboot, compare the service state and the HTTP results against the [recorded post-reboot evidence](../evidence/README.md#post-reboot).

The [report](report-fr.pdf#page=41) contains the original configuration annexes and the complete lab methodology.
