# Recorded lab evidence

[Project overview](../README.md) · [Lab setup](../docs/setup.md)

The records below are selected from the final lab backup. Match client test windows to EVE timestamps in UTC, then check the source and destination addresses, SID, and action. The IPS ICMP and SYN records come from the timestamp-verified repeat runs.

## IDS

| Scenario | Recorded client output | EVE records |
| --- | --- | --- |
| ICMP echo | [Three replies](ids/icmp-client.txt) | [Three allowed alerts](ids/icmp-alerts.jsonl) |
| HTTP test file | [HTTP response](ids/http-client.txt) | [HTTP events and alert](ids/http-events.jsonl) |
| TCP SYN | 21 alerts in the recorded run | [Allowed alerts](ids/syn-alerts.jsonl) |

## IPS

| Scenario | Recorded client output | EVE records |
| --- | --- | --- |
| ICMP echo | [Zero replies and successful HTTP controls](ips/icmp-client.txt) | [Three blocked alerts](ips/icmp-alerts.jsonl) |
| HTTP test file | [Timeout between two HTTP 200 controls](ips/http-client.txt) | [Blocked alert](ips/http-alerts.jsonl) |
| TCP SYN | 21 alerts in the recorded run | [Allowed alerts](ips/syn-alerts.jsonl) |

The [Nginx access log excerpt](ips/http-nginx-access.txt) shows the two successful homepage requests from the IPS HTTP test.

## Post-reboot

- [Gateway startup](post-reboot/gateway-startup.txt) records the changed boot ID, active IPS unit, NFQ mode, and loaded rules.
- [Gateway network state](post-reboot/gateway-network.txt) records the interface, route, and forwarding settings.
- [Client HTTP output](post-reboot/http-client.txt) shows a timeout for the test file between two successful homepage requests.
- [EVE HTTP and alert records](post-reboot/http-events.jsonl) show the two HTTP 200 control responses and the blocked test request.
