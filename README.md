# Automation of Web Infrastructure and Monitoring using Ansible

This project contains an automated infrastructure-as-code solution using Ansible to provision, secure, and monitor a multi-tier web ecosystem deployed across twin remote AWS EC2 instances running Ubuntu 22.04.

---

## 🏗️ System Architecture Overview

The target infrastructure isolates operations into separate managed instances tied within a shared execution context:

1. **Web Host (`[web]`)**: Spawns the dynamic frontend stacks (WordPress application server, custom Jinja2 Nginx dynamic Reverse Proxy, and the telemetry micro-agent container).
2. **Database Host (`[db]`)**: Provisions the dedicated MySQL database container isolated from public ingress interfaces.
3. **Security Constraints**: Structural configurations open internal database access port `3306` strictly to traffic coming from the web host interface, explicitly blocking generic `0.0.0.0/0` calls.

---

## 🔧 Modular Ansible Roles

The orchestration splits deployment tasks logically across dedicated infrastructure blueprints to ensure maintainability:

* **docker** — Bootstraps core Docker components and registers official repository keys across both computing hosts.
* **wordpress** — Provisions decoupled container networks linking application execution steps back to backend database assets.
* **nginx** — Deploys custom Reverse Proxy configuration sheets mapped via dynamic **Jinja2 templates**, implementing automatic configuration reload handlers.
* **monitoring** — Spawns an isolated **Ubuntu 22.04 + Cron** telemetry container running background host health scripts (`disk_monitor.sh`, `ram_monitor.sh`, `log_watcher.sh`).

---

## 🌐 DNS Domain Mapping (A-Record Routing)

In strict accordance with deployment guidelines, edge domain mapping is decoupled from core server playbooks and managed manually:

* **DNS Provider**: Amazon Route 53 (Hosted Zone configuration mapping `nazarii.work.gd`).
* **Configuration**: A root **A-Record** links target routing directly to the assigned AWS public IPv4 interface (`18.213.106.110`).
* **Verification**: Public web address traffic requests seamlessly drop straight into the active Nginx edge proxy gateway container on port `80`.

---

## 🔐 Configuration Security & Principles

* **Ansible Vault**: All sensitive application variables, administrator credentials, and database passwords are encrypted inside an automated vault layer (`--ask-vault-pass`), preventing plaintext exposure inside public repositories.
* **Tag Selection Support**: Tasks support atomic runtime selection via continuous filtering tags (`--tags docker`, `--tags wordpress`, `--tags nginx`, `--tags monitoring`).

---

## 💻 Execution & Deployment Manual

Ensure environment variables and host address definitions inside your configuration inventory sheets match up before running tasks.

### Structure Integrity & Dry-Run Mapping
Inspect execution task indexes securely across remote endpoints before validating execution runs:
```bash
ansible-playbook -i inventory.ini site.yml --list-tasks --ask-vault-pass