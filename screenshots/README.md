# Screenshots in this folder

These images are embedded in the main README.

- `01-dashboard-problem-raised.png` — High problem `Nginx container down on server 1` on the dashboard, web scenario Failed 1
- `02-dashboard-resolved.png` — Dashboard after recovery, both hosts Available, web scenarios Ok 2, problem recovery time shown
- `03-pagerduty-incident-triggered.png` — PagerDuty incident created from the Zabbix problem
- `04-pagerduty-incident-acknowledged.png` — Incident acknowledged by the on-call responder
- `05-pagerduty-incident-resolved.png` — Incident resolved automatically after recovery
- `06-docker-compose-down.png` — Nginx container stopped on server1 during the chaos test
- `07-hosts-all-zbx-green.png` — Monitoring > Hosts, all three hosts ZBX green
- `08-dashboard-top-widgets.png` — Dashboard top widgets: host availability, web scenarios Ok 2, problems
- `09-dashboard-cpu-memory-graphs.png` — CPU and memory graphs for server1 and server2
- `10-dashboard-docker-containers-graph.png` — Docker containers running graph, value 1 on both servers

Still to add if needed:

1. Monitoring > Latest data — Docker container items for server1 and server2
2. Monitoring > Web monitoring — both Nginx website scenarios OK

Do not commit screenshots showing passwords, private keys or integration keys.
