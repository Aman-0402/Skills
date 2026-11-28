---
name: reference-pentagi
description: "PentAGI (vxcontrol/pentagi): self-hosted autonomous penetration testing system, for authorized targets only"
---

PentAGI is a self-hosted multi-agent system for autonomous penetration testing. It runs tools such as nmap, Metasploit and sqlmap inside Docker containers and produces reports. It is a separate application, not a Claude plugin or skill.

> **Authorized use only.** Test only systems you own or have explicit written permission to assess. The agent acts on its own, so confirm the scope before starting a run.

Repo: https://github.com/vxcontrol/pentagi
License: MIT according to the repository page. The repository also has `EULA.md`, which was not reviewed; read it first.

Requirements: Docker and Docker Compose (or Podman), at least 2 vCPU, 4 GB RAM and 20 GB free disk, internet access, and at least one LLM provider key or a local model.

Cost: the software is free. Cloud model and search API usage is billed by those providers.

Install: follow the repository README, which offers an installer and a Docker Compose path. After setup the web interface is at `localhost:8443`.

Security cautions (several come from a summary of the README, so confirm them there):

- The installer needs root or `docker` group access, which is equivalent to root on the host.
- Do not mount the Docker socket into agent containers. The project warns that this lets the agent take over the whole machine.
- Run it on a separate or disposable machine, not on a work computer.
- Change the default admin password at first login.
- Each flow publishes network ports, by default on all interfaces. Restrict them with a firewall.
- Deleting a flow does not delete its data on disk.
