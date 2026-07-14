# Multi-Cloud Automated Governance & Hardening
## Acme Corporation — 50-Tenant VM Estate
**Deliverable:** 15-minute technical strategy presentation  
**Candidate preparation document**

---

## Presentation structure (~15 minutes)

| Slide | Topic | Time |
|-------|-------|------|
| 1 | Problem & constraints | 1 min |
| 2 | Design principles | 1 min |
| 3 | Reference architecture | 2 min |
| 4 | Toolchain choice | 1 min |
| 5 | Pillar 1 — Drift management | 3 min |
| 6 | Pillar 2 — Patching lifecycle | 3 min |
| 7 | Pillar 3 — Hardening baseline | 3 min |
| 8 | Pillar 4 — Observability & compliance | 2 min |
| 9 | Rollout plan & risks | 1 min |

---

## Slide 1 — Problem & constraints

**Situation**
- 50 single-tenant Linux VMs across fragmented cloud providers (AWS, Azure, GCP, on-prem, regional hosts).
- Each VM runs an isolated Docker Compose stack: Vue.js frontend, PHP middleware, multiple backend microservices.
- Database is out of scope (external).

**Constraints**
- No manual per-machine intervention at scale.
- Tenant isolation must be preserved — one tenant's remediation must never affect another.
- No concurrent downtime across the entire fleet during patching.
- No vendor-locked observability or governance tooling.

**Goal**
One unified, vendor-agnostic control plane that enforces baselines, patches automatically, hardens continuously, and proves compliance.

---

## Slide 2 — Design principles

1. **Git is the source of truth** — desired state for OS, Docker daemon, Compose files, sysctl, firewall rules, and hardening profiles lives in version control.
2. **Agentless reach, lightweight agents for telemetry** — configuration enforcement uses SSH (no cloud-provider APIs required); small OSS agents (node_exporter, promtail, osquery) only for observability and drift signals.
3. **Outbound-only connectivity** — VMs initiate connections to the control plane and observability stack. No inbound management ports exposed on tenant hosts.
4. **Wave-based change** — all fleet-wide changes roll out in controlled batches; never patch all 50 VMs simultaneously.
5. **Detect → report → remediate** — continuous auditing with automated correction for known-safe drifts; human approval gate for destructive changes.

---

## Slide 3 — Reference architecture

```mermaid
flowchart TB
    subgraph ControlPlane["Control plane (provider-agnostic)"]
        Git["Git repo\n(desired state)"]
        CI["CI pipeline\n(lint, InSpec, molecule)"]
        AWX["AWX / Semaphore\n(job orchestration)"]
        Git --> CI --> AWX
    end

    subgraph TenantVM["Each of 50 tenant VMs"]
        SSH["sshd (management)"]
        OS["Hardened Linux host"]
        Docker["Docker daemon\n(hardened)"]
        Compose["Docker Compose\nVue / PHP / microservices"]
        Agents["node_exporter\npromtail / osquery\nFalco"]
        OS --> Docker --> Compose
        Agents --> OS
        Agents --> Docker
    end

    subgraph Observability["Central observability (OSS)"]
        Prom["Prometheus"]
        Loki["Loki / OpenSearch"]
        Graf["Grafana\n(single pane)"]
        Alert["Alertmanager"]
        Prom --> Graf
        Loki --> Graf
        Prom --> Alert
    end

    AWX -->|"SSH + Ansible"| SSH
    Agents -->|"HTTPS outbound"| Prom
    Agents -->|"HTTPS outbound"| Loki
    FalcoEvt["Falco events"] --> Alert
```

**Key insight:** The control plane is cloud-neutral. It does not care whether a VM runs on AWS, Azure, or a regional host — only that it is reachable via SSH and can push metrics/logs outbound.

---

## Slide 4 — Automation toolchain choice

| Layer | Tool | Why |
|-------|------|-----|
| **Desired state & IaC** | Git + Ansible roles | Agentless, SSH-native, multi-cloud proven, idempotent |
| **Orchestration UI** | AWX (upstream Tower) or Semaphore | Scheduled jobs, RBAC, audit trail, approval workflows |
| **Compliance validation** | OpenSCAP + InSpec | CIS/STIG baselines, machine-readable reports |
| **Drift detection** | osquery + Ansible `--check` | Continuous state queries + periodic dry-run diffs |
| **Runtime security** | Falco | Container syscall anomalies, policy-as-code |
| **Metrics** | Prometheus + node_exporter + cAdvisor | Vendor-neutral, pull or push via agent |
| **Logs** | Promtail → Loki (or Fluent Bit → OpenSearch) | No proprietary log lock-in |
| **Dashboards** | Grafana | Unified compliance, security, and app health |
| **Image supply chain** | Harbor + Trivy + cosign | Scan and sign images before rollout |

**Rejected alternatives (with reason)**
- **Terraform/Pulumi alone** — provision VMs, but do not enforce ongoing OS/container runtime state on existing hosts.
- **Cloud-native tools only** (AWS SSM, Azure Arc, GCP OS Config) — vendor fragmentation across 50 hosts defeats unified governance.
- **Kubernetes** — overkill; tenants are single-VM Compose appliances, not a shared cluster.
- **Chef/Puppet with always-on agents** — heavier footprint; agentless Ansible is simpler for detached VMs.

---

## Slide 5 — Pillar 1: Cross-cloud drift management & remediation

### Detection (three layers)

**Layer A — Declarative baseline in Git**
```
repo/
  inventory/          # 50 hosts grouped by cloud/wave
  roles/
    host-hardening/
    docker-daemon/
    compose-stack/
  playbooks/
    enforce-baseline.yml
    detect-drift.yml
```

Every sysctl, package version, Docker daemon config, Compose file, firewall rule, and AppArmor profile is committed and peer-reviewed.

**Layer B — Scheduled compliance scans**
- **InSpec profiles** run nightly via AWX against each host (SSH).
- **OpenSCAP** generates XCCDF results mapped to CIS Linux Benchmark Level 1.
- Failures are tagged `drift_type: config|package|service|security` and pushed to Grafana as compliance score per host.

**Layer C — Continuous osquery differential**
- osquery runs queries every 5 minutes: installed packages, listening ports, crontabs, docker info, file hashes of critical configs (`/etc/docker/daemon.json`, compose files, `/etc/sysctl.d/`).
- Results ship to Loki; a Grafana alert fires when a hash or package version diverges from Git-defined expected state.

### Remediation flow

```mermaid
flowchart LR
    A["Drift detected"] --> B{"Severity?"}
    B -->|"Low: package pin, sysctl"| C["Auto-remediate\nAnsible enforce playbook"]
    B -->|"Medium: compose version"| D["Wave rollout\n5 hosts at a time"]
    B -->|"High: firewall, root access"| E["Alert + manual approval\nin AWX"]
    C --> F["Re-scan InSpec\nconfirm compliance"]
    D --> F
    E --> F
```

**Ansible remediation (idempotent)**
```yaml
# detect-drift.yml (simplified)
- hosts: tenants
  serial: "{{ wave_size | default(5) }}"
  roles:
    - host-hardening      # sysctl, sshd, packages
    - docker-daemon       # daemon.json, userns-remap
    - compose-stack       # pull images, recreate if changed
  post_tasks:
    - name: Run InSpec compliance profile
      command: inspec exec profiles/acme-tenant --target ssh://{{ inventory_hostname }}
```

**Anti-drift guardrails**
- `ansible-playbook --check` runs hourly in report-only mode; no changes, just diff output.
- AIDE (Advanced Intrusion Detection Environment) on each host alerts on unauthorized file modifications to `/etc`, `/usr/bin`, Docker configs.
- Git webhook blocks merges unless Molecule tests pass against a representative multi-container test VM.

### Talking point
> "We do not ask each cloud provider whether the host is compliant — we measure the host directly and enforce the same playbook everywhere."

---

## Slide 6 — Pillar 2: Automated multi-container patching lifecycle

### Patch categories & cadence

| Category | Examples | Cadence | Strategy |
|----------|----------|---------|----------|
| **OS security** | kernel, openssl, glibc | Weekly scan; critical CVE within 72h | unattended-upgrades + Ansible reboot orchestration |
| **Docker daemon** | docker-ce, containerd | Monthly (or critical CVE) | Pin version in Ansible; rolling apt upgrade |
| **Base images** | php:8.3-fpm, node:20-alpine | On CVE or scheduled monthly | CI rebuild → Trivy scan → Harbor → wave deploy |
| **Microservices** | app version bumps | On release | Blue-green within VM |

### No-concurrent-downtime rollout model

**Wave schedule (50 hosts)**
- Divide into **10 waves of 5 hosts** (grouped by cloud region + tenant tier).
- Only **one wave active** at a time for OS/daemon changes.
- Within a wave: `serial: 1` (one VM at a time) for reboot-required patches.
- Compose/image updates: `serial: 2` with health-check gates.

```mermaid
gantt
    title Example monthly patch window (no fleet-wide downtime)
    dateFormat  YYYY-MM-DD
    section Wave 1-3
    OS + Docker patches (5 hosts/wave)  :w1, 2026-07-01, 3d
    section Wave 4-6
    OS + Docker patches (5 hosts/wave)  :w2, after w1, 3d
    section Wave 7-10
    OS + Docker patches (5 hosts/wave)  :w3, after w2, 3d
    section All waves
    Image rollout (compose pull/up)     :img, after w3, 5d
```

### Per-VM patch playbook (zero-downtime Compose update)

1. **Pre-check** — InSpec pass, disk space, `docker compose ps` healthy.
2. **Pull new images** — `docker compose pull` (old containers still serving traffic).
3. **Recreate one service at a time** — order: microservices → PHP → Vue (reverse dependency).
4. **Health gate** — HTTP check on PHP `/health` and each microservice endpoint; rollback on failure.
5. **Post-check** — InSpec + smoke test; mark wave complete before next wave starts.

```yaml
# compose-update.yml (excerpt)
- hosts: "{{ target_wave }}"
  serial: 2
  max_fail_percentage: 0
  tasks:
    - name: Pull updated images
      community.docker.docker_compose_v2:
        project_src: /opt/acme/stack
        pull: always
    - name: Recreate PHP middleware
      community.docker.docker_compose_v2:
        project_src: /opt/acme/stack
        services: php
        state: present
        recreate: always
    - name: Wait for health endpoint
      uri:
        url: "http://127.0.0.1:8080/health"
        status_code: 200
      retries: 12
      delay: 5
```

### OS kernel reboots without tenant outage (where possible)
- Schedule during tenant maintenance window (per-tenant cron in inventory).
- Use **livepatch** (Canonical/Ubuntu) for kernel CVEs when reboot is not immediately required.
- When reboot is required: pre-notification webhook, graceful `docker compose stop` with 30s timeout, reboot, `docker compose up -d`, health gate.

### Rollback
- Compose: `docker compose up -d` with previous image tag from Git tag history.
- OS: snapshot/backup before wave (provider-agnostic via LVM snapshot or cloud-agnostic pre-patch tarball of `/etc`).

### Talking point
> "We never patch 50 machines at once. We patch 5, prove health, then advance — the fleet is always mostly online."

---

## Slide 7 — Pillar 3: Host, daemon, and inter-container hardening

### Zero-Trust baseline (enforced via Ansible, verified via InSpec)

#### A. Host kernel & OS

| Control | Implementation |
|---------|----------------|
| CIS Level 1 | OpenSCAP xccdf profile |
| Kernel sysctl | `net.ipv4.ip_forward=0`, `kernel.kptr_restrict=2`, `fs.protected_hardlinks=1` |
| SSH | Key-only, `PermitRootLogin no`, `MaxAuthTries 3`, AllowUsers `deploy` |
| Firewall | nftables default-deny; allow 80/443 inbound only |
| Integrity | AIDE on `/etc`, `/usr/bin`, `/opt/acme` |
| Auditing | auditd rules for privileged commands, Docker socket access |
| Auto-updates | `unattended-upgrades` for security repos only |

#### B. Docker daemon hardening

```json
// /etc/docker/daemon.json (enforced)
{
  "icc": false,
  "live-restore": true,
  "userland-proxy": false,
  "no-new-privileges": true,
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" },
  "default-ulimits": {
    "nofile": { "Name": "nofile", "Hard": 64000, "Soft": 64000 }
  }
}
```

| Control | Implementation |
|---------|----------------|
| Socket access | Only `deploy` user in `docker` group; no root socket binding |
| Authorization | Docker AuthZ plugin (e.g., `casbin`) — block `--privileged`, `--net=host`, socket mounts |
| Registry trust | Harbor with TLS; `DOCKER_CONTENT_TRUST=1` for production pulls |
| Daemon audit | auditd watches `/var/run/docker.sock` |

#### C. Container capabilities & sandboxing

**Compose defaults (all services)**
```yaml
services:
  php:
    read_only: true
    security_opt:
      - no-new-privileges:true
      - apparmor:acme-php
    cap_drop: [ALL]
    cap_add: [NET_BIND_SERVICE]
    tmpfs: [/tmp, /var/run]
    networks: [frontend, backend]
```

| Layer | Hardening |
|-------|-----------|
| **Vue (frontend)** | Read-only rootfs; no backend network access; only port 80 exposed via reverse proxy |
| **PHP (middleware)** | AppArmor profile; access to backend network only; secrets via Docker secrets (not env files) |
| **Microservices** | Internal bridge network; no public ports; mTLS between PHP and services (optional upgrade) |
| **Capabilities** | `cap_drop: ALL` on every container; minimal `cap_add` per role |
| **User namespaces** | `userns-remap` enabled on daemon where compatible |

#### D. Inter-container network isolation

```mermaid
flowchart LR
    Internet --> Nginx["nginx\n(reverse proxy)"]
    Nginx --> Vue["vue\n(frontend net)"]
    Vue --> PHP["php\n(frontend + backend net)"]
    PHP --> MS1["microservice-a\n(backend net only)"]
    PHP --> MS2["microservice-b\n(backend net only)"]
    MS1 -.-x Internet
    MS2 -.-x Internet
```

- Three Docker networks: `frontend`, `backend`, `internal`.
- `icc: false` on daemon prevents implicit cross-network chatter.
- nftables rules on host enforce that only nginx binds 80/443.

### Talking point
> "Zero-Trust here means every layer — kernel, daemon, container, and network — has a deny-by-default posture verified continuously, not configured once."

---

## Slide 8 — Pillar 4: Distributed observability & compliance auditing

### Design: outbound telemetry, central OSS stack

Each VM runs lightweight agents that **push or expose** data outbound to a central stack (self-hosted or neutral SaaS like Grafana Cloud — optional, not required).

| Signal | Agent | Backend | Purpose |
|--------|-------|---------|---------|
| Host metrics | node_exporter | Prometheus | CPU, mem, disk, patch pending |
| Container metrics | cAdvisor | Prometheus | Per-container resource use |
| Logs | promtail | Loki | Compose logs, auth.log, auditd |
| Compliance | InSpec → JSON | Grafana | CIS score per host, drift history |
| Security events | Falco | Alertmanager → Grafana | Syscall anomalies, priv escalation |
| State drift | osquery | Loki + alerts | Package/config diffs |

### Single pane of glass (Grafana dashboards)

1. **Fleet compliance heatmap** — 50 hosts × CIS controls; red/amber/green.
2. **Patch status** — kernel pending, last reboot, image tag vs expected.
3. **Security events** — Falco alerts by tenant, severity timeline.
4. **Application health** — PHP/microservice response times from blackbox_exporter probes.
5. **Drift feed** — osquery diffs with Ansible remediation job link.

### No vendor lock-in guarantees

- All components are **OSS** (Prometheus, Loki, Grafana, Falco, osquery, InSpec).
- Agents communicate over **standard HTTPS**; no cloud-provider log API required.
- Dashboards and alert rules stored as **Git-managed Grafana provisioning**.
- Migration path: swap Loki for OpenSearch, or Prometheus for VictoriaMetrics, without touching tenant VMs.

### Log pipeline (example)

```
Tenant VM:
  docker compose logs → json-file
  promtail tails /var/lib/docker/containers/*, /var/log/auth.log, /var/log/audit/audit.log
  promtail → HTTPS → Loki (central)

Central:
  Grafana Explore + dashboards
  Alertmanager: compliance < 95%, Falco CRITICAL, patch age > 30 days
```

### Talking point
> "Every tenant pushes telemetry out. We never depend on AWS CloudWatch, Azure Monitor, or GCP Logging — the observability contract is identical on host 1 and host 50."

---

## Slide 9 — Rollout plan & risks

### Phased rollout (8 weeks)

| Week | Milestone |
|------|-----------|
| 1–2 | Git repo, Ansible roles, inventory of 50 hosts, test lab VM |
| 3 | Deploy observability agents; baseline dashboards (read-only) |
| 4 | InSpec/OpenSCAP compliance scan (report-only, no remediation) |
| 5 | Enable auto-remediation for low-risk drifts (sysctl, packages) |
| 6 | First wave-based OS/Docker patch cycle (waves 1–3) |
| 7 | Full hardening enforcement (AppArmor, cap_drop, network segmentation) |
| 8 | Full fleet patching + compliance SLA ≥ 98% |

### Risks & mitigations

| Risk | Mitigation |
|------|------------|
| SSH unreachable on some clouds | Bastion/jump host per provider; fallback async queue |
| Patch breaks one tenant's app | `serial: 1`, health gates, automatic compose rollback |
| Docker socket is attack surface | AuthZ plugin, auditd, Falco rule on socket access |
| Observability overload | Per-tenant log rate limits; Loki cardinality controls |
| Team skill gap on Ansible | AWX job templates abstract playbooks; Git-reviewed changes only |

---

## Appendix A — Speaker notes (one-liners per slide)

1. **Problem** — "Fifty isolated appliances, fifty potential snowflakes."
2. **Principles** — "Git defines truth; Ansible enforces it; waves contain blast radius."
3. **Architecture** — "One control plane, SSH in, metrics out, cloud-agnostic."
4. **Toolchain** — "Ansible + AWX for enforcement; Prometheus + Grafana for proof."
5. **Drift** — "Detect with InSpec and osquery; remediate with idempotent playbooks."
6. **Patching** — "Ten waves, five hosts each; health gates between every step."
7. **Hardening** — "CIS host, locked daemon, cap-drop containers, segmented networks."
8. **Observability** — "OSS stack, outbound agents, one Grafana fleet view."
9. **Rollout** — "Eight weeks: observe first, remediate second, patch in waves."

---

## Appendix B — Likely interview questions & answers

**Q: Why Ansible over Salt/Chef?**  
A: Agentless SSH fits detached multi-cloud VMs with no inbound ports. Low agent footprint aligns with tenant isolation. Large community for Docker/Linux hardening roles.

**Q: How do you handle a provider that blocks SSH from your control plane?**  
A: Provider-specific jump bastion in inventory; alternatively, a minimal pull-based runner (e.g., ansible-pull or a cron-triggered git-sync + local ansible-playbook) on a schedule.

**Q: What if two tenants need different PHP versions?**  
A: Version is parameterized in host_vars; Git still holds truth. Compliance measures "matches declared version," not "same version everywhere."

**Q: How is this Zero-Trust?**  
A: No implicit trust between containers (network segmentation, icc:false), no privileged containers, continuous verification (Falco, InSpec), least-privilege socket access, default-deny firewall.

**Q: How do you prove compliance to auditors?**  
A: OpenSCAP XCCDF reports + InSpec JSON archived in object storage; Grafana historical compliance; immutable Git audit trail for every baseline change.

---

## Appendix C — Optional demo assets to build

If you want a live demo during the presentation, prepare:

1. A `docker-compose.yml` for the Vue/PHP/microservice stack with hardening applied.
2. One Ansible playbook (`enforce-baseline.yml`) with `--check` output showing drift.
3. A Grafana screenshot with a 5-host compliance heatmap (can be simulated).

---

*End of presentation document*
