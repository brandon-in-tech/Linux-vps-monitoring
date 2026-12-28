<p align="center">
  <img src="assets/brandons-logo.png" alt="Brandon's logo, BS IT Professional" width="220">
</p>

<h1 align="center">Plexura: Server Monitoring</h1>

<p align="center">
  Live monitoring for Plexura, the Linux server I set up and run myself.<br>
  Built with Docker, Prometheus and Grafana.
</p>

![Grafana dashboard during a CPU stress test](assets/dashboard.png)

## The server

Plexura is my own Linux VPS. I set it up and I look after it: the Plex media server,
user accounts, SSH access, updates and reboots.

<p align="center">
  <img src="assets/plexura-server.png" alt="Plexura login banner over SSH" width="460">
</p>

| | |
| --- | --- |
| **System** | Ubuntu 24.04 LTS |
| **CPU** | 12 cores |
| **Memory** | 47 GB |
| **Disk** | 386 GB |
| **Runs** | Plex, Docker and this monitoring stack |
| **Access** | SSH, with separate user accounts and a custom login banner |

## Why I added monitoring

Plexura was already up and running, but I had no easy way to see how it was doing.
I could log in and run commands, but that only shows one moment. I wanted to:

- See CPU, RAM, disk and network use on one page
- Look back at what happened, not just what is happening now
- Do it without opening the dashboard to the internet

## How it works

```mermaid
flowchart LR
    A[Plexura] --> B[Node Exporter<br>reads the stats]
    B --> C[Prometheus<br>stores them every 15s]
    C --> D[Grafana<br>draws the dashboard]
    D -->|SSH tunnel| E[My PC]
```

## What I chose and why

| Choice | Why |
| --- | --- |
| **Docker Compose** | The whole stack is in one file and starts with one command |
| **Node Exporter** | Reads the server's stats and has read-only access to its files |
| **Prometheus** | Keeps a history of the stats, so I can look back in time |
| **Grafana** | Turns the numbers into graphs that are easy to read |
| **Listening on `127.0.0.1` only** | None of the three can be reached from the internet |
| **SSH tunnel** | I reach the dashboard through the SSH login I already use, with no extra open ports |
| **Docker volumes** | My data and dashboards are kept when the containers are replaced |

## Testing it

To check that the dashboard shows real load, I ran a stress test on 8 of Plexura's 12 cores:

```bash
stress-ng --cpu 8 --timeout 120s
```

CPU use jumped from under 10% to over 70%, and it showed up on the dashboard, as you can see
in the screenshot at the top.

All three containers running:

![Docker containers running](assets/containers.png)

## A problem I ran into

**What was wrong:** the first version worked, but the network graph showed only a few kb/s,
which was far too low.

**Why:** Node Exporter was on Docker's own private network, so it was measuring the
container's traffic instead of the server's.

**The fix:** I moved the stack to the host's network with `network_mode: host`. That would
normally let other machines reach the services, so I also set each one to listen on
`127.0.0.1` only. The graph then showed the server's real traffic.

## Run it yourself

You need a Linux server with Docker installed.

**1. On the server**, download the project and start it:

```bash
git clone https://github.com/brandon-in-tech/vps-monitoring.git
cd vps-monitoring
docker compose up -d
```

**2. On your own computer**, open the tunnel and leave it running:

```bash
ssh -L 3000:localhost:3000 user@your-server
```

**3. In your browser:**

1. Open `http://localhost:3000`, log in with `admin` / `admin` and set a new password
2. Add a Prometheus data source with the URL `http://127.0.0.1:9090`
3. Import dashboard ID `1860` ([Node Exporter Full](https://grafana.com/grafana/dashboards/1860))

## What I learned

- How to run several services together with Docker Compose
- How Docker networking changes what a container can see
- How to reach a private service safely through an SSH tunnel
- To check that the numbers make sense, not just that the graphs load

## What's next

- [ ] Send an alert when CPU or disk use gets too high
- [ ] Send an alert when Plex goes down
- [ ] Set up the Grafana data source and dashboard automatically
