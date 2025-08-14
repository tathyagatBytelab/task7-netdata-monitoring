# 🖥️ Task 7 – Netdata Monitoring with Docker

## 📂 Project Structure
```
task7-netdata-monitoring/
├── screenshots/
│ ├── cpu.png # CPU usage chart
│ ├── memory.png # Memory usage chart
│ ├── disk.png # Disk usage chart
│ ├── docker.png # Docker container metrics chart
└── README.md # Documentation for the task
```

---

##  Objective
Set up **Netdata** in a Docker container to monitor system and application performance in real-time, and capture metrics for CPU, Memory, Disk, and Docker containers.

---
## 🛠 Steps We Followed
1. Pulled and ran Netdata Docker image.
2. Accessed the dashboard at http://localhost:19999.
3. Monitored CPU, Memory, Disk, and Docker container stats.
4. Checked Netdata logs inside the container.
### **1. Created Project Folder**

mkdir task7-netdata-monitoring
cd task7-netdata-monitoring
mkdir screenshots

## 2. Ran Netdata in Docker (with Docker Monitoring Enabled)

docker run -d --name=netdata \
  -p 19999:19999 \
  --cap-add SYS_PTRACE \
  --security-opt apparmor=unconfined \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /proc:/host/proc:ro \
  -v /sys:/host/sys:ro \
  -v /etc/passwd:/host/etc/passwd:ro \
  netdata/netdata

- #This mounts the Docker socket so Netdata can read other container metrics.

## 3. Started Additional Containers for Testing
We ran two Nginx containers so Docker metrics would appear:

- docker run -d --name test-nginx nginx
- docker run -d --name test-nginx2 nginx

## 4. Accessed Netdata Dashboard
Opened browser → http://localhost:19999

Navigated through System Overview, CPU, Memory, Disks, and Containers → Docker

Verified live metrics for both the host and containers.

## 📸 Screenshots
![System & CPU Usage](screenshots/1.png)
![Memory Usage](screenshots/2.png)
![Disk Usage](screenshots/3.png)
![Docker Metrics](screenshots/5.png)
![Container & vm Cgoups](screenshots/4.png)
