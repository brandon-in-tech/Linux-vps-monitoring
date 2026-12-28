<p align="center">
  <img src="assets/brandons-logo.png" alt="Brandon's logo, BS IT Professional" width="220">
</p>

<h1 align="center">Plexura: Linux Server Monitoring &amp; Hardening</h1>

<p align="center">
  Monitoring and SSH hardening for the Ubuntu server behind Plexura, the web agency I co-founded.<br>
  Built with Docker, Prometheus and Grafana.
</p>

![Grafana dashboard during a CPU stress test](assets/dashboard.png)

## The server

Plexura is a small web development agency I co-founded. This is the Ubuntu VPS that hosts our
back-end web apps. I administer it: user accounts, SSH access, updates, monitoring and security.

<p align="center">
  <img src="assets/plexura-server.png" alt="Plexura login banner over SSH" width="460">
</p>

| | |
| --- | --- |
| **System** | Ubuntu 24.04 LTS |
| **CPU** | 12 cores |
| **Memory** | 47 GB |
| **Disk** | 386 GB |
| **Runs** | Back-end web apps, Docker and this monitoring stack |
| **Access** | SSH keys only, a separate account for each user, no root or password login |

## Why I added monitoring

The server was already up and running, but I had no easy way to see how it was doing.
I could log in and run commands, but that only shows one moment. I wanted to:

- See CPU, RAM, disk and network use on one page
- Look back at what happened, not just what is happening now
- Do it without opening the dashboard to the internet

## How it works

```mermaid
flowchart LR
    A[Plexura VPS] --> B[Node Exporter<br>reads the stats]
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

To check that the dashboard shows real load, I ran a stress test on 8 of the server's 12 cores:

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

## Securing the server

While working on this project I also checked how people log in to the server, and found a real risk.

**What I found:** password login and direct root login were both turned on, and the logs showed
**7,977 failed password attempts in 24 hours**. Bots do this to any server on the internet.

![7,977 failed password attempts, with root and password login turned on](assets/ssh-before.png)

**What I did:**

1. Went through the successful logins in the SSH logs, not just the failed ones
2. Checked that every user already had a working SSH key, so nobody would be locked out
3. Turned off root login and password login in a separate config file that is easy to undo:

   ```
   PermitRootLogin no
   PasswordAuthentication no
   KbdInteractiveAuthentication no
   ```

4. Checked the config for mistakes with `sshd -t` before restarting SSH, and kept a second session
   open as a way back in

**The result:** both are off, and the server has no failed services.

![Root and password login turned off](assets/ssh-after.png)

To prove it, I tried to log in without my key and was refused:

![Login without a key is refused](assets/ssh-denied.png)

## Run it yourself

You need a Linux server with Docker installed.

**1. On the server**, download the project and start it:

```bash
git clone https://github.com/brandon-in-tech/Linux-vps-monitoring.git
cd Linux-vps-monitoring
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
- To test every login before locking one down, and to always keep a way back in

## Maintenance log

| Date | What I did | Result |
| --- | --- | --- |
| 2026-12-28 | Set up monitoring with Prometheus and Grafana | Live dashboard for CPU, RAM, disk and network |
| 2026-12-28 | Installed system updates and restarted into the new kernel | No updates left, no failed services |
| 2026-12-28 | Turned off root and password login over SSH | Only SSH keys are accepted |

## What's next

- [ ] Send an alert when CPU or disk use gets too high
- [ ] Send an alert when a web app goes down
- [ ] Set up the Grafana data source and dashboard automatically
