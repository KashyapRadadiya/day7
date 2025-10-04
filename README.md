# 🖥️ Task 7: Monitor System Resources Using Netdata

## Objective
Install and visualize system and app performance metrics using Netdata and Docker.

## Tools Used
- Docker
- Netdata (open-source monitoring tool)

## Steps
1. Installed Docker
2. Ran Netdata container:
   ```bash
   docker run -d --name=netdata -p 19999:19999 netdata/netdata
3. Accessed dashboard at http://localhost:19999
4. Monitored CPU, Memory, Disk, and Docker containers
5. Explored alerts and logs in /var/log/netdata