# Zabbix Monitoring Setup on AWS EC2

Monitoring of two application servers with Zabbix 7.0 LTS. One master node runs Zabbix Server, Frontend and MySQL as systemd services. Two application nodes run Nginx as Docker containers through Docker Compose. Zabbix Agent 2 on the application nodes collects host metrics and Docker container metrics. Web scenarios verify that both websites are reachable and serving the expected page.

## Architecture

```
                        +-----------------------------+
                        |        zabbix-master        |
                        |  Zabbix Server (10051)      |
                        |  Zabbix Frontend (8080)     |
                        |  MySQL 8.0 (3306, local)    |
                        |  Zabbix Agent 2 (10050)     |
                        +--------------+--------------+
                                       |
                    TCP 10050 (passive checks, server polls agent)
                    TCP 10051 (active checks, agent pushes data)
                                       |
              +------------------------+------------------------+
              |                                                 |
   +----------+-----------+                          +----------+-----------+
   |       server1        |                          |       server2        |
   |  Zabbix Agent 2      |                          |  Zabbix Agent 2      |
   |  Docker + Compose    |                          |  Docker + Compose    |
   |  Nginx container :80 |                          |  Nginx container :80 |
   +----------------------+                          +----------------------+
```

| Node | Role | Instance type | Private IP | Public IP |
|---|---|---|---|---|
| zabbix-master | Zabbix Server, Frontend, MySQL, Agent 2 | t3.medium | 10.0.1.162 | 13.235.103.206 |
| server1 | Application server, Agent 2, Docker, Nginx | t3.small | 10.0.1.173 | 3.109.132.200 |
| server2 | Application server, Agent 2, Docker, Nginx | t3.small | 10.0.2.225 | 13.127.165.176 |

All nodes run Ubuntu 24.04 LTS in ap-south-1. Public IPs change when instances stop and start, so treat them as lab values. Private IPs are the stable identity inside the VPC.

## Key terminologies used in this setup

Each term below is explained with where it was used in this build, so the meaning stays tied to real work instead of a definition to memorize.

- **Host** - A machine under monitoring. Here: server1, server2, and the Zabbix server itself.
- **Item** - One thing being collected, defined by a name, a type, a key, an update interval and units. Here: CPU utilization, Memory utilization, Containers running.
- **Item key** - The code that tells the agent exactly what to collect, for example `system.cpu.util` or `docker.info`.
- **History** - Every collected value stored in the database, one entry per interval. Graph lines are history entries joined together.
- **Trends** - Hourly summaries of history, used for long term graphs.
- **Trigger** - A rule that decides when data becomes a problem. Here: `last(/server1/docker.containers.running)=0` raises a High problem when no container is running.
- **Event** - The record created when a trigger fires. When the value returns to normal, a recovery event closes the problem.
- **Severity** - How serious a problem is, from Information and Warning up to High and Disaster. The container down triggers here are High.
- **Template** - A ready made set of items, triggers and graphs linked to a host. Here: `Linux by Zabbix agent` and `Docker by Zabbix agent 2`.
- **LLD (low level discovery)** - Automatic discovery of things like disks, network interfaces and containers, so items are created without manual work. The Docker template discovered the Nginx container on its own.
- **Web scenario** - A check where the Zabbix Server opens a web page itself and verifies the status code and page content. Here: both Nginx homepages, checked every minute.
- **Action** - What happens when a problem occurs, for example sending a notification. Here: `Send High problems to PagerDuty`.
- **Media type** - The channel used to send a notification, for example email or a webhook. Here: the PagerDuty webhook media type.
- **Macro** - A reusable value written as `{$NAME}`. Here: `{$ZABBIX.URL}` holds the frontend URL used inside PagerDuty incidents.
- **Passive and active checks** - In passive checks the server polls the agent on port 10050. In active checks the agent pushes data to the server on port 10051. This setup uses passive checks.
- **Acknowledge** - Marking a problem or incident as seen and being worked on. In Zabbix it is the Update button on a problem, in PagerDuty it is the Acknowledge button on an incident.
- **Escalation** - Passing an unacknowledged alert to the next person. PagerDuty escalation policies handle this.
- **Maintenance** - A planned window where alerts are paused for a host, used before patching or deployments.
- **Discovery** - Finding new hosts or services automatically on the network.
- **Proxy** - A collector placed in another location that gathers data from nearby hosts and forwards it to the main server. Not used in this lab.
- **Housekeeper** - The Zabbix process that deletes old history and trends so the database does not grow forever.
- **Trapper** - An item that receives data pushed from outside, for example with `zabbix_sender`, instead of the server asking for it.
- **SNMP** - A way to monitor network devices like routers and switches without installing an agent.

## Step 1: AWS network setup

Created a VPC `zabbix-vpc` with CIDR 10.0.0.0/16, DNS hostnames and DNS resolution enabled, using the VPC and more option.

- Public subnet 10.0.1.0/24 in ap-south-1a
- Public subnet 10.0.2.0/24 in ap-south-1b
- Private subnet 10.0.11.0/24 in ap-south-1a
- Private subnet 10.0.12.0/24 in ap-south-1b
- NAT gateway: None. All three nodes sit in public subnets through the Internet Gateway, which keeps the lab simple and avoids NAT cost. In production the nodes would sit in private subnets behind a load balancer and a bastion or VPN.

Security groups were created first with basic rules, then cross reference rules were added, because each group needs to reference the other.

`sg-zabbix-master`

| Port | Source | Purpose |
|---|---|---|
| 22 | My IP | SSH |
| 8080 | My IP | Zabbix frontend |
| 10051 | sg-app-nodes | Active checks from agents |
| 10050 | sg-zabbix-master (itself) | Master self monitoring |

`sg-app-nodes`

| Port | Source | Purpose |
|---|---|---|
| 22 | My IP | SSH |
| 80 | Anywhere | Nginx website |
| 10050 | sg-zabbix-master | Passive checks from Zabbix Server |

MySQL port 3306 is never opened in any security group. It listens on localhost only.

## Step 2: Install Zabbix Server on the master node

Zabbix is installed as a service from packages, not as a container. Only the applications on the other nodes run as containers.

```bash
sudo hostnamectl set-hostname zabbix-master
sudo timedatectl set-timezone Asia/Kolkata
sudo apt update && sudo apt upgrade -y

wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_7.0+ubuntu24.04_all.deb
sudo dpkg -i zabbix-release_latest_7.0+ubuntu24.04_all.deb
sudo apt update

sudo apt install -y zabbix-server-mysql zabbix-frontend-php zabbix-nginx-conf zabbix-sql-scripts zabbix-agent2 mysql-server
```

Versions after install: Zabbix Server 7.0.32, Zabbix Agent 2 7.0.32, MySQL 8.0.46.

Create the database. Zabbix stores all hosts, items, history and configuration in MySQL, so the server cannot start without it. utf8mb4 is used so all characters are supported.

```bash
sudo mysql -uroot -p
```

```sql
create database zabbix character set utf8mb4 collate utf8mb4_bin;
create user 'zabbix'@'localhost' identified by '<DB_PASSWORD>';
grant all privileges on zabbix.* to 'zabbix'@'localhost';
set global log_bin_trust_function_creators = 1;
quit;
```

Import the initial schema. This takes one to two minutes and shows no progress bar, so do not interrupt it.

```bash
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix
```

Note: if the import is interrupted, some tables already exist and a retry fails with `ERROR 1050 (42S01): Table 'role' already exists`. The fix is to drop and recreate the database, then import again.

```sql
drop database zabbix;
create database zabbix character set utf8mb4 collate utf8mb4_bin;
grant all privileges on zabbix.* to 'zabbix'@'localhost';
```

Configure the server and frontend.

```bash
# Database password for the Zabbix Server
sudo sed -i 's/^# DBPassword=.*/DBPassword=<DB_PASSWORD>/' /etc/zabbix/zabbix_server.conf

# Frontend on port 8080
sudo sed -i 's/server_name.*/server_name _;/' /etc/zabbix/nginx.conf
sudo sed -i '/listen.*8080/s/^#//' /etc/zabbix/nginx.conf

# PHP timezone
sudo sed -i 's|; php_value\[date.timezone\] =.*|php_value[date.timezone] = Asia/Kolkata|' /etc/zabbix/php-fpm.conf

sudo systemctl restart zabbix-server zabbix-agent2 nginx php8.3-fpm
sudo systemctl enable zabbix-server zabbix-agent2 nginx php8.3-fpm
sudo systemctl status zabbix-server
```

Open the frontend at `http://<master-public-ip>:8080` and complete the setup wizard. The pre installation summary should show MySQL, localhost, port 3306, database zabbix, user zabbix. After Install and Finish, log in with the default credentials, username `Admin` and password `zabbix`. These defaults are the same on every Zabbix install because they ship inside the imported schema, so changing the Admin password is the first production step.

At this point the master monitors itself. The dashboard shows Zabbix server running Yes on localhost:10051, version 7.0.32, one host Available, and CPU data flowing.

## Step 3: Install Zabbix Agent 2 on the application nodes

Run on server1 and server2. First verify you are on the correct node. Each EC2 instance has its own public IP, and the private IP is the real identity check after every SSH login.

```bash
ip a | grep "inet 10"   # server1 = 10.0.1.173, server2 = 10.0.2.225
```

```bash
sudo hostnamectl set-hostname server1        # server2 on the second node
sudo timedatectl set-timezone Asia/Kolkata

wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_7.0+ubuntu24.04_all.deb
sudo dpkg -i zabbix-release_latest_7.0+ubuntu24.04_all.deb
sudo apt update
sudo apt install -y zabbix-agent2
```

Configure the agent. `Server` is the address allowed to poll this agent for passive checks. `ServerActive` is where the agent pushes active checks. `Hostname` must match the host name in the Zabbix UI exactly, otherwise the server will not accept the data.

```bash
sudo sed -i 's/^Server=.*/Server=10.0.1.162/' /etc/zabbix/zabbix_agent2.conf
sudo sed -i 's/^ServerActive=.*/ServerActive=10.0.1.162/' /etc/zabbix/zabbix_agent2.conf
sudo sed -i 's/^Hostname=.*/Hostname=server1/' /etc/zabbix/zabbix_agent2.conf
sudo systemctl restart zabbix-agent2
sudo systemctl enable zabbix-agent2
grep -E "^Server=|^ServerActive=|^Hostname=" /etc/zabbix/zabbix_agent2.conf
```

On server2 the same commands are used with `Hostname=server2`.

On the master node the agent config stays as `Server=127.0.0.1`, `ServerActive=127.0.0.1`, `Hostname=Zabbix server`, because that name matches the pre built host in the UI. The OS hostname of the master is `zabbix-master`, which is a separate thing from the agent config hostname.

Test connectivity from the master. This proves TCP 10050 works between master and agents.

```bash
sudo apt install -y zabbix-get
zabbix_get -s 10.0.1.173 -p 10050 -k system.uptime
zabbix_get -s 10.0.2.225 -p 10050 -k system.uptime
```

Both returned a number (uptime in seconds), which confirms the agents are reachable.

Note: ping between nodes failed in this lab and was skipped. Zabbix uses TCP ports 10050 and 10051, not ICMP, so ping is not required for monitoring to work.

## Step 4: Add hosts and templates in the Zabbix UI

In the frontend, go to Data collection, then Hosts, then Create host.

For server1:

- Host name: `server1`
- Visible name: `server1`
- Host groups: `Linux servers`
- Templates: `Linux by Zabbix agent`
- Interface: Agent, IP `10.0.1.173`, port `10050`

For server2 the same, with IP `10.0.2.225`.

A template is a ready made set of items, triggers and graphs, so checks do not have to be built by hand for every host. After one to two minutes the ZBX availability icon turns green, which means the agent is reachable and data is flowing. Item counts grow after low level discovery runs.

![All three hosts with ZBX green](screenshots/07-hosts-all-zbx-green.png)

## Step 5: Run the application with Docker Compose

Install Docker on both application nodes.

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker ubuntu
sudo usermod -aG docker zabbix
sudo systemctl restart zabbix-agent2
```

The `zabbix` user is added to the docker group so Agent 2 can read the Docker socket. Without this, Zabbix receives no container data.

The application is Nginx running as a container through Docker Compose. The Compose file documents the image, port, restart policy and volume in one place, and one command restarts everything. Compose files are in this repo under `docker-compose/server1/` and `docker-compose/server2/`.

```yaml
services:
  nginx:
    image: nginx:latest
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html:ro
```

```bash
mkdir -p ~/nginx-app
cd ~/nginx-app
# place docker-compose.yml and index.html here
sudo docker compose up -d
sudo docker ps
curl -I http://localhost
```

The page served by server1 says `Hello from server1 - Zabbix monitored app` and server2 says `Hello from server2 - Zabbix monitored app`. Both were verified in the browser through their public IPs.

## Step 6: Docker container monitoring

Test Docker data from the master first.

```bash
zabbix_get -s 10.0.1.173 -p 10050 -k docker.info
zabbix_get -s 10.0.2.225 -p 10050 -k docker.info
```

Both returned JSON with `ContainersRunning: 1`, which confirms Agent 2 can see Docker.

Then link the `Docker by Zabbix agent 2` template to both hosts in the UI (Data collection, Hosts, host, Templates, Update). Container discovery then runs automatically. In Monitoring, Latest data, items like `Container /nginx-app-nginx-1` appear with CPU usage, PIDs count, Dead status and exit code.

## Step 7: Web scenarios

A running container does not prove the website works for a user. A web scenario makes the Zabbix Server open the page itself and check the status code and page content.

For each host, go to Data collection, Hosts, host, then Web under Configuration, then Create web scenario.

Server1 scenario:

- Name: `Nginx website server1`
- Update interval: 1m
- Step name: `Homepage`
- URL: `http://10.0.1.173/`
- Required status codes: `200`
- Required string: `Hello from server1`

Server2 scenario is the same with URL `http://10.0.2.225/` and required string `Hello from server2`.

The private IP is used in the URL because the check runs from the master inside the VPC. Both scenarios were verified with status OK in Web monitoring. A scenario needs at least one step, otherwise saving fails with `Field "Steps" is mandatory`.

## Step 8: Dashboard

Created a dashboard named `Application Servers Monitoring` so the whole setup is visible on one screen.

Widgets added:

- Host availability, filtered to host group Linux servers, so server up and down status is visible at a glance
- Problems, showing recent problems for the Linux servers group
- Graph: server1 CPU utilization
- Graph: server2 CPU utilization
- Graph: server1 Memory utilization
- Graph: server2 Memory utilization
- Graph: Docker containers running on server1 and server2, flat at value 1 when healthy
- Web monitoring, showing both Nginx scenarios with Ok and Failed counts

Graph widgets use a data set with host patterns (for example `server1`) and item patterns (for example `CPU utilization` or `Memory utilization`).

![Dashboard top widgets, host availability, web scenarios and problems](screenshots/08-dashboard-top-widgets.png)

![CPU and memory graphs for both servers](screenshots/09-dashboard-cpu-memory-graphs.png)

![Docker containers running graph at value 1 for both servers](screenshots/10-dashboard-docker-containers-graph.png)

![Dashboard after recovery, both hosts available and web scenarios OK](screenshots/02-dashboard-resolved.png)

## Step 9: Alerting with PagerDuty

A dashboard only shows data. Alerting is what wakes someone up when something breaks.

Custom triggers were created on both hosts so a stopped container raises a problem:

- Name: `Nginx container down on server 1`, Severity: High, Expression: `last(/server1/docker.containers.running)=0`
- Name: `Nginx container down on server 2`, Severity: High, Expression: `last(/server2/docker.containers.running)=0`

PagerDuty was connected as the notification channel:

- A PagerDuty service named `Zabbix Monitoring` was created with the Zabbix integration, with the account owner as the on-call responder.
- In Zabbix, Alerts, Media types, the built-in PagerDuty webhook media type was enabled.
- The PagerDuty integration key was added under Users, Admin, Media, with type PagerDuty. The key itself is never written in this repo.
- A trigger action named `Send High problems to PagerDuty` was created with conditions severity greater than or equals High and host group equals Linux servers. Both operations and recovery operations send a message to Admin via PagerDuty, so incidents open on problem and close on recovery.
- The global macro `{$ZABBIX.URL}` was set to the frontend URL. Without it the webhook fails with `URL value "{$ZABBIX.URL}" must contain a schema`, which shows up in Reports, Action log.

## Step 10: Chaos test

The full alert flow was tested end to end on server1:

1. `sudo docker compose down` stopped the Nginx container.
2. Zabbix raised the High problem `Nginx container down on server 1`, and the web scenario for server1 went to Failed.
3. PagerDuty created incident `Problem: Nginx container down on server 1` and sent an email notification.
4. The incident was acknowledged in PagerDuty.
5. `sudo docker compose up -d` restarted the container.
6. Zabbix marked the problem RESOLVED and the PagerDuty incident closed automatically through the recovery operation.

This is the same cycle used in real projects: problem, page, acknowledge, fix, auto close.

Stopping the container on server1:

![Docker Compose down on server1](screenshots/06-docker-compose-down.png)

Problem raised in Zabbix, with the server1 web scenario failed:

![High problem raised on the dashboard](screenshots/01-dashboard-problem-raised.png)

PagerDuty incident triggered:

![PagerDuty incident triggered](screenshots/03-pagerduty-incident-triggered.png)

Incident acknowledged by the on-call responder:

![PagerDuty incident acknowledged](screenshots/04-pagerduty-incident-acknowledged.png)

Incident resolved automatically after the container was restarted:

![PagerDuty incident resolved](screenshots/05-pagerduty-incident-resolved.png)

## Verification checklist

- Zabbix Server service is active and the frontend shows server running Yes on localhost:10051
- `zabbix_get` for `system.uptime` works from master to both agents
- `zabbix_get` for `docker.info` returns ContainersRunning 1 for both nodes
- All three hosts show ZBX green in Monitoring, Hosts
- Both websites open in the browser through public IPs
- Both web scenarios show status OK
- Dashboard shows both hosts Available, CPU and memory graphs with live data
- Docker containers running graph shows value 1 for both hosts and web scenarios show Ok 2
- Stopping a container raises a High problem, creates a PagerDuty incident, and restarting it resolves both

## Ports used

| Port | Component | Direction |
|---|---|---|
| 22 | SSH | Laptop to all nodes |
| 80 | Nginx container | Browser to app nodes |
| 8080 | Zabbix Frontend | Browser to master |
| 10050 | Zabbix Agent 2 | Master to agents (passive checks) |
| 10051 | Zabbix Server | Agents to master (active checks) |
| 3306 | MySQL | Localhost on master only |

## Notes and lessons from this build

- The agent Hostname in `zabbix_agent2.conf` must match the host name in the Zabbix UI exactly. A mismatch gives `host not found` in the agent log and no data.
- Verify the private IP with `ip a | grep "inet 10"` after every SSH login. Running one node's commands on another node is an easy mistake when every terminal looks the same.
- The schema import has no progress bar. Interrupting it leaves partial tables, and the fix is to drop and recreate the database before importing again.
- Ping is not needed for Zabbix. The checks that matter are TCP 10050 and 10051.
- The warning `Linux: Number of installed packages has been changed` after installing Docker is an information notice, not a failure. ZBX green plus flowing data means connectivity and configuration are fine.
- Default frontend credentials Admin / zabbix are the same on every install. Change the Admin password before any real use.

## What is next

- More custom triggers, for example CPU above 80 percent for 5 minutes, disk above 80 percent, website down
- Read `zabbix_server.conf` and `zabbix_agent2.conf` line by line and document the important settings
- Automate this setup with Ansible for both provisioning and configuration, so it can be recreated from code. Recovery of Zabbix data can use a MySQL dump restore for a full restore with history, or a UI export import for a fresh start with the same hosts and dashboard. Use one of the two, never both.
