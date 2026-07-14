# Multi-Cloud Automated Governance & Hardening

Technical case study presentation for Acme Corporation's 50-tenant, multi-cloud Docker VM estate.

## Contents

| File | Description |
|------|-------------|
| `multi-cloud-governance-slides.html` | Interactive 15-slide presentation (Reveal.js) |
| `multi-cloud-governance-presentation.md` | Full strategy document, speaker notes, and Q&A |

## View the presentation

Open `multi-cloud-governance-slides.html` in a browser, or serve it locally:

```bash
python3 -m http.server 8765
# open http://localhost:8765/multi-cloud-governance-slides.html
```

### Controls

- **Navigate:** arrow keys or spacebar
- **Speaker notes:** press `S`
- **Fullscreen:** press `F`
- **Export PDF:** append `?print-pdf` to the URL, then print to PDF

## Assessment coverage

1. Cross-cloud drift management & remediation
2. Automated multi-container patching lifecycle
3. Host, daemon, and inter-container hardening
4. Distributed observability & compliance auditing

## Toolchain

Ansible · AWX · InSpec · OpenSCAP · osquery · Falco · Prometheus · Loki · Grafana
