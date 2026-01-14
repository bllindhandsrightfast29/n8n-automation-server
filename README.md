# n8n Automation Server

## CCC Internal Workflow Automation Platform

This project sets up [n8n](https://n8n.io) - an open-source workflow automation tool - on the CCC Mac Desktop server.

---

## Server Info

| Property | Value |
|----------|-------|
| **Server** | Mac Desktop |
| **IP Address** | `10.0.0.217` |
| **n8n Port** | `5678` |
| **Access URL** | `http://10.0.0.217:5678` |

### Existing Services on This Server
- MediaMTX (ports 8554, 1935, 8888, 8889)
- Helpdesk Flask App (port 5000)
- Cloudflare Tunnel

---

## What is n8n?

n8n is a workflow automation tool that connects apps and services together. Think of it like Zapier or Make.com, but:
- **Free & Open Source**
- **Self-hosted** (your data stays on your server)
- **200+ integrations** (Gmail, Slack, GitHub, databases, APIs)
- **Visual workflow builder** (drag and drop)

### Use Cases for CCC
- Auto-forward contract alerts from SAM.gov
- Sync Jira tickets to Slack notifications
- Backup Google Drive folders automatically
- Monitor server health and alert on issues
- Process incoming emails and route them

---

## Project Phases

### Phase 1: Environment Setup
- Verify Mac Desktop access and specs
- Install/verify Node.js (v18+)
- Install n8n via npm

### Phase 2: Network Access
- Configure n8n to bind to 0.0.0.0
- Test access from other computers on network
- (Optional) Expose via Cloudflare Tunnel

### Phase 3: Production Setup
- Create LaunchDaemon for auto-start on boot
- Configure data persistence
- Build first test workflow

---

## Quick Start (After Setup Complete)

```bash
# SSH to Mac Desktop
ssh 247takadminstator@10.0.0.217

# Start n8n manually
n8n start

# Access in browser
open http://10.0.0.217:5678
```

---

## Resources

- [n8n GitHub](https://github.com/n8n-io/n8n)
- [n8n Documentation](https://docs.n8n.io/)
- [n8n Community](https://community.n8n.io/)
- [Workflow Templates](https://n8n.io/workflows/)

---

## Issue Tracking

All tasks are tracked as GitHub Issues in this repo. Use the Projects board for Kanban view.

---

*Project Owner: Demari Brown*
*Created: January 2026*
