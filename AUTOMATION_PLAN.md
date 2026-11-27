# Zabbix Automation Plan (Finalized 2026-11-27, Ansible-only update)

Goal: Recreate the whole Zabbix setup from code if an EC2 is compromised or
lost, and share it with a peer or mentor so they can spin up the same setup.

Mentor update 2026-11-27: approach approved. This is practice, so a fresh
start (UI import, no old history) is acceptable for the current run. The
dump-based way is kept below for future use when old data must be restored.
The client stack uses Ansible only for both provisioning and configuration
management, so this project sticks to Ansible; Terraform is ignored for
this project (it remains a general skill, just not used here).

## Final formula

Ansible (provisioning + install) + one of (UI import OR DB dump restore)

- Current practice run: Ansible + UI import (fresh start, same configs and
  widgets, no old history)
- Future, when old data is needed: Ansible + DB dump restore (UI config +
  old history, as it was)

Never do dump restore and UI import together; they overlap and would
duplicate config. If a dump is restored, no import is needed.

Bash shell scripts are out. Ansible is used because it is idempotent
(it states what should exist and is safe to re-run) and can target all
three servers at once.

## Layer 1: Ansible provisioning - infra

Ansible AWS modules create the same infra that was built by hand:

- VPC 10.0.0.0/16, public subnets 10.0.1.0/24 (ap-south-1a) and
  10.0.2.0/24 (ap-south-1b), private subnets 10.0.11.0/24 and
  10.0.12.0/24, NAT None
- Security groups: sg-zabbix-master (22 My IP, 8080 My IP, 10051 from
  sg-app-nodes, 10050 from itself), sg-app-nodes (22 My IP, 80 anywhere,
  10050 from sg-zabbix-master only)
- 3 EC2 Ubuntu 24.04: zabbix-master t3.medium, server1 t3.small,
  server2 t3.small. Fixed private IPs: master 10.0.1.162,
  server1 10.0.1.173, server2 10.0.2.225 (so agent config never changes)
- Undecided option (not yet confirmed): separate EBS data volume for
  MySQL on master, mounted at /var/lib/mysql, so OS disk and DB data
  stay separate. Default root EBS also works; decide before building.
- Provisioning outputs (public and private IPs) build the Ansible
  inventory for the install playbooks

## Layer 2: Ansible - install

Master playbook:
- hostname zabbix-master, timezone Asia/Kolkata
- Zabbix 7.0 repo, install zabbix-server-mysql, zabbix-frontend-php,
  zabbix-nginx-conf, zabbix-sql-scripts, zabbix-agent2, mysql-server
- Create zabbix database (utf8mb4 / utf8mb4_bin) and user, import schema
- Set DBPassword in zabbix_server.conf (password from Ansible Vault or
  variable, never committed), Nginx listen 8080 + server_name _,
  PHP timezone Asia/Kolkata
- Master agent: Server/ServerActive 127.0.0.1, Hostname "Zabbix server"
- Start and enable zabbix-server, zabbix-agent2, nginx, php8.3-fpm

Agent playbook (server1, server2):
- hostname server1 / server2, timezone Asia/Kolkata
- Install zabbix-agent2, config Server/ServerActive = 10.0.1.162,
  Hostname = server1 / server2
- Install Docker + docker-compose-v2, add ubuntu and zabbix users to
  docker group, restart agent
- Copy Nginx Compose files and index.html, docker compose up -d

## Layer 3: Data - UI import now, dump kept for future

All Zabbix UI data (hosts, templates, web scenarios, dashboards, users,
history) lives in MySQL. Config files on disk come from Ansible.

- UI export/import (current run): export hosts and the dashboard from
  the Zabbix UI (Data collection > Hosts, Dashboards > All dashboards,
  YAML/JSON) into zabbix-export/ in this repo. Import recreates hosts,
  template links, web scenarios and the dashboard with widgets in the
  same places, but graphs start empty (fresh start). Built-in templates
  (Linux by Zabbix agent, Docker by Zabbix agent 2) already exist on a
  fresh install, and fixed private IPs mean imported host IPs match
  with no edits.
- Import automation: the import itself runs as a step inside the
  Ansible playbook via the Zabbix API (community.zabbix collection),
  so one ansible-playbook run covers provisioning, install, and import
  of hosts/templates/web scenarios/dashboard with no browser work.
- DB dump (future use, saved on request): mysqldump of the zabbix
  database, taken daily to S3. Restore brings UI config and history
  up to the dump time. Note: a dump also carries Zabbix users and
  password hashes, so a peer receiving a dump logs in with the dump's
  Admin credentials; for peer sharing without old data, prefer UI
  export so the peer sets their own password.

## Recovery cases

1. Peer sharing, fresh (current practice): Ansible + UI import.
   Peer gets the same setup with a fresh start and sets their own password.
2. Peer sharing, with old data (future): Ansible + dump restore.
   Dump is a file, so it can be sent anywhere, across accounts/regions.
3. Compromise (future): Ansible + dump restore.
   Never restore the compromised disk (AMI/EBS snapshot would carry the
   malware). Build clean from code, restore only the data.
4. Normal loss, no compromise: AMI launch is fastest (about 5 minutes,
   data up to the AMI point). AMI is immutable; a new AMI is created each
   time, it is never updated in place.

## Repo structure

- README.md - stepwise task write-up
- AUTOMATION_PLAN.md - this file
- ansible/ - provisioning + master and agent playbooks, inventory
- docker-compose/ - server1 and server2 Nginx compose files
- configs/ - sanitized example config files (no passwords)
- zabbix-export/ - UI export files for import
- screenshots/ - proof images

## Execution order

1. Finish the dashboard on the current setup (server2 Memory graph,
   Docker and Web widgets, Save changes), chaos test, screenshots,
   Admin password change
2. Take the UI export from the current setup (hosts + dashboard);
   also take a first DB dump as a backup artifact for the future path
3. Write Ansible provisioning + install playbooks (this doubles as
   Ansible revision: inventory, modules, handlers, variables, Vault)
4. Add the API import step (community.zabbix) to the playbook
5. Full test: recreate fresh via Ansible, import, verify data flows
6. Create one AMI of the master as a fast-recovery bonus
7. Update README with the automation section, push to GitHub
   (still needs GitHub username + public/private choice)
