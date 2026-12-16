# Jira Docker Sandbox

A lightweight and reproducible sandbox environment for running Atlassian Jira Data Center with Docker Compose.  
Useful for testing, plugin development, data generation, and verification before Cloud migration.

---

## Features

- Jira Data Center (official Docker image): https://hub.docker.com/r/atlassian/jira-software
- PostgreSQL: https://hub.docker.com/_/postgres
- Persistent Docker volumes
- Utility scripts:
  - run.sh — Start Jira + PostgreSQL
  - stop.sh — Stop running containers
  - reset.sh — Remove volumes (dangerous)
  - backup.sh — Backup Jira & PostgreSQL volumes
  - restore.sh — Restore from latest backups

---

## Repository Structure

jira-docker-sandbox/  
├── docker-compose.yml       # Jira 12.0 (default) + PostgreSQL\
├── docker-compose.yml.jira-11.3  # Jira 11.3 LTS\
├── docker-compose.yml.jira-10.3  # Jira 10.3 LTS\
├── run.sh                   # Start services  
├── stop.sh                  # Stop services  
├── reset.sh                 # Reset volumes (dangerous)  
├── backup.sh                # Backup volumes  
├── restore.sh               # Restore volumes  
└── README.md                # This file

---

## Requirements

- Docker  
- Docker Compose plugin  
- macOS/Linux (WSL2 should work, not fully tested)

---

## Usage

### Start Jira

`./run.sh` starts Jira 12.0.0. If you have existing Jira 11.3 data, stop the
containers and back up both volumes before upgrading. Jira 12 requires a
[full reindex after the upgrade](https://confluence.atlassian.com/jirasoftware/jira-software-12-0-x-release-notes-1721012950.html).
Do not start an older Jira version against upgraded volumes.

```
./run.sh
```

### Run Jira 11.3 instead

To keep using your existing 11.3 volumes, run these commands instead of
`./run.sh` and `./stop.sh`:

```sh
docker compose -f docker-compose.yml.jira-11.3 up -d
docker compose -f docker-compose.yml.jira-11.3 down
```

For a separate sandbox, add `-p jira113` after `docker compose` in both
commands. Stop the other stack first because the host ports are shared.
The backup and restore scripts target the default project's volumes.

### Check Jira log
```
docker exec -it jira-docker-sandbox-jira-1 bash
tail -f /var/atlassian/application-data/jira/log/atlassian-jira.log
```

### Access Jira
Once the container is running, open:

http://localhost:8080

You should see the Jira setup wizard or your restored instance.

You can get a license for testing here:

https://developer.atlassian.com/platform/marketplace/timebomb-licenses-for-testing-server-apps/

### Stop Jira
```
./stop.sh
```

### Reset all volumes (dangerous)
```
./reset.sh
```

### Backup volumes
```
./backup.sh
```

### Restore from the latest backups
```
./restore.sh
```

---

## Notes

- Volumes are persistent unless removed with `reset.sh`.
- Backups are stored as tar.gz files in the repository directory.
- Restore script automatically finds the latest backup.

---

## Reference Links

- Jira Software Release Notes: https://confluence.atlassian.com/jirasoftware/jira-software-release-notes-776821069.html
- Atlassian End of Support Policy: https://confluence.atlassian.com/support/atlassian-end-of-support-policy-201851003.html

---

## Acknowledgements

This repository was originally forked from:  
https://github.com/collabsoft-net/example-jira-app-with-docker-compose  
Thanks to the original authors for providing a helpful baseline.
