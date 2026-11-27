# Config notes for this build

These are notes on what was set in this lab, not copies of the live conf files. Read the live files on the nodes with:

Master: `sudo grep -v '^#' /etc/zabbix/zabbix_server.conf | grep -v '^$'`
App nodes: `sudo grep -v '^#' /etc/zabbix/zabbix_agent2.conf | grep -v '^$'`

## zabbix_server.conf (master: zabbix-master, 10.0.1.162)

- ListenPort 10051 — agents push active checks here; verify in UI System information widget (Zabbix server is running Yes, Details localhost:10051) or `sudo ss -tlnp | grep 10051`. Not a browser URL; browser uses frontend port 8080.
- DBHost / DBName / DBUser / DBPassword — MySQL on localhost, database `zabbix`, user `zabbix`. Password is set on the node only, never commit it.
- StartHTTPPollers — runs the web scenarios for both Nginx sites.
- StartPollers / StartTrappers / StartPingers / StartDiscoverers, CacheSize / HistoryCacheSize / TrendCacheSize / ValueCacheSize, Timeout, AlertScriptsPath / ExternalScripts, FpingLocation, StatsAllowedIP — defaults for this lab size; learn each with why before changing.

## zabbix_agent2.conf (server1: 10.0.1.173, server2: 10.0.2.225)

- Server=10.0.1.162 — master allowed to poll for passive checks (TCP 10050).
- ServerActive=10.0.1.162 — where the agent pushes active checks (TCP 10051).
- Hostname=server1 / Hostname=server2 — must match the UI host name exactly, otherwise data is rejected.
- ListenPort 10050, StartAgents, BufferSize / BufferSend, Timeout, Include (Docker plugin) — defaults for this lab.
- Master agent stays Server=127.0.0.1, ServerActive=127.0.0.1, Hostname=Zabbix server, matching the pre-built UI host.

## Frontend

- Browser URL: http://13.235.103.206:8080 (master public IP, lab value — changes on stop/start).
- Default login Admin / zabbix ships with every install; change the Admin password before any real use.
