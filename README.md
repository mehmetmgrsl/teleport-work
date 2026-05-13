## Teleport - Identity-Native Infrastructure Access

**"The perimeter is dead. Long live identity."**
> Teleport replaces VPNs and bastions with cryptographic identity - zero trust access for every engineer, every resource, every environment.


### The Problem: Why VPNs and Bastions Fail

Traditional access models were built for a world that no longer exists — a world with a clear network boundary, where "inside" meant trusted and "outside" meant untrusted.

```
Old model:
┌─────────────────────────────────────────┐
│            Corporate Network            │
│                                         │
│  [Engineer] ──VPN──► [Firewall] ──►    │
│                           │             │
│              ┌────────────┼──────────┐  │
│              │  once inside:         │  │
│              │  move freely anywhere │  │
│              │  SSH, K8s, DBs, all   │  │
│              └───────────────────────┘  │
└─────────────────────────────────────────┘

Problem: one breach = full lateral movement
```

### What Goes Wrong

| Pain Point | Reality |
|---|---|
| **VPN complexity** | Certificate management, split tunneling, DNS conflicts, per-region config |
| **Bastion maintenance** | Jump hosts become single points of failure and are expensive to maintain |
| **Lateral movement** | Once inside the network, an attacker (or compromised credential) can reach everything |
| **No session visibility** | You know *that* someone logged in — not *what* they did |
| **IP-based access** | Firewall rules don't know who a person is, only where they are |
| **Duplicate RBAC** | Access rules defined once in VPN, again in each application, again in each cluster |

---

### The Solution: Teleport

```
New model (Teleport):
                    ┌──────────────────────────────────┐
                    │         Teleport Proxy            │
                    │                                  │
[Engineer] ──mTLS──►│  1. Authenticate (SSO/MFA)       │
(anywhere)          │  2. Authorize (RBAC policy)      │──► SSH Server
                    │  3. Issue short-lived cert        │──► Kubernetes
                    │  4. Record session                │──► Database
                    │  5. Audit every action            │──► Internal App
                    └──────────────────────────────────┘

Result: identity IS the perimeter. No implicit trust. Ever.
```

Teleport is an **open-source**, **identity-native** access platform. It provides:

- **Zero Trust access** to SSH, Kubernetes, databases, and internal web apps
- **Short-lived certificates** instead of static credentials or passwords
- **Session recording** — full audit trail of every command, every query
- **One access layer** — replace VPN + bastion + per-app RBAC with a single control plane

### Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    TELEPORT CLUSTER                      │
│                                                          │
│  ┌─────────────┐    ┌─────────────┐   ┌─────────────┐  │
│  │  Auth       │    │  Proxy      │   │  Audit Log  │  │
│  │  Service    │◄──►│  Service    │   │  (S3/local) │  │
│  │             │    │  :3080      │   │             │  │
│  │ issues      │    │ (Web + API) │   │ records all │  │
│  │ short-lived │    │             │   │ sessions    │  │
│  │ certs       │    └──────┬──────┘   └─────────────┘  │
│  └─────────────┘           │                            │
└───────────────────────────┼────────────────────────────┘
                             │ encrypted mTLS tunnel
            ┌────────────────┼────────────────────┐
            ▼                ▼                     ▼
     ┌─────────────┐  ┌────────────┐      ┌──────────────┐
     │ SSH Node    │  │ Kubernetes │      │  Database    │
     │ Agent       │  │ Agent      │      │  Agent       │
     │ (teleport)  │  │ (teleport) │      │  (teleport)  │
     └─────────────┘  └────────────┘      └──────────────┘
```

#### Key Components

| Component | Role |
|---|---|
| **Auth Service** | Certificate authority. Issues short-lived certs to users and services. |
| **Proxy Service** | The entry point. Handles web UI, `tsh` CLI, and all protocol proxying. |
| **Node/Agent** | Runs alongside each resource (SSH, K8s, DB). Connects back to proxy. |
| **Audit Log** | Immutable record of every session, command, and login event. |


### How It Works — Step by Step

```
1. Engineer runs:  tsh login --proxy=teleport.company.com

2. Browser opens → SSO (Okta / GitHub / Google)
   + MFA prompt

3. Teleport Auth issues a short-lived certificate
   (valid for 8–12 hours, then expires automatically)

4. Engineer runs:  tsh kube login my-cluster
   → Certificate scoped to that specific cluster

5. kubectl get pods
   → proxied through Teleport
   → recorded in audit log
   → attributed to "jane@company.com", not "10.0.1.5"

6. Certificate expires → access gone automatically
   No revocation needed. No credential rotation.
```


### Teleport vs VPN — Side by Side

| Capability | Teleport | VPN + Bastion |
|---|---|---|
| **Security model** | Identity perimeter | Network perimeter |
| **Credential type** | Short-lived certificate (hours) | Long-lived password / key (years) |
| **Access scope** | Per-resource, per-role | Broad network segment |
| **Lateral movement risk** | Minimal — each connection isolated | High — once inside, roam freely |
| **Session recording** | Full — every command, every query | None |
| **Audit attribution** | By identity (email) | By IP address |
| **Offboarding** | Remove from IdP → access gone | Revoke VPN cert + remove from each system |
| **Remote work** | Works from anywhere, natively | Often breaks with split DNS, home routers |
| **Operational overhead** | One policy layer | VPN config + firewall rules + bastion + app RBAC |


### What Teleport Protects

```
         ┌────────────────────────────────────────────┐
         │              Teleport Access               │
         │                                            │
         │   🖥️  SSH Servers    (Linux, Windows)       │
         │   ☸️  Kubernetes     (any cluster, any cloud)│
         │   🗄️  Databases      (Postgres, MySQL, Redis)│
         │   🌐  Web Apps       (internal dashboards)  │
         │   💻  Desktops       (Windows RDP)          │
         │   🤖  Workloads      (service-to-service)   │
         │                                            │
         └────────────────────────────────────────────┘
```

### Run Teleport Locally (macOS)

#### Prerequisites

- macOS with Homebrew
- `minikube` (for Kubernetes testing)

#### Step 1 — Install

```bash
brew install teleport
```

#### Step 2 — Configure

```bash
teleport configure \
  --cluster-name=localhost \
  --public-addr=localhost:3080 \
  --output=/Users/$USER/teleport.yaml

# Fix data directory (default requires root)
sed -i '' "s|/var/lib/teleport|/Users/$USER/teleport-data|g" /Users/$USER/teleport.yaml
```

#### Step 3 — Start

```bash
teleport start --config=/Users/$USER/teleport.yaml
```

Open `https://localhost:3080` — accept the self-signed certificate warning.

#### Step 4 — Create Admin User

```bash
tctl --config=/Users/$USER/teleport.yaml users add admin --roles=editor,access
```

Follow the invite link printed in the terminal. Set your password and configure MFA (Google Authenticator or similar).

![teleport-ui](teleport-ui.png)

#### Step 5 — Login via CLI

```bash
tsh login --proxy=localhost:3080 --user=admin --insecure
```

#### Step 6 — Connect to Kubernetes

```bash
# Start minikube if not running
minikube start

# Add kubernetes_service to teleport.yaml, then restart teleport
# List available clusters
tsh kube ls

# Login to a cluster
tsh kube login minikube --insecure

# Use kubectl as normal — now proxied through Teleport
kubectl get pods -A
```

All `kubectl` commands are now **recorded** and visible in the Teleport UI under **Audit**.


### Quick Reference

```bash
# Login
tsh login --proxy=<proxy-addr> --user=<username>

# List Kubernetes clusters
tsh kube ls

# Connect to a cluster
tsh kube login <cluster-name>

# List SSH nodes
tsh ls

# SSH into a node
tsh ssh <user>@<node-name>

# List active sessions
tsh sessions ls

# See audit log (CLI)
tctl --config=teleport.yaml audit events

# Add a user
tctl --config=teleport.yaml users add <username> --roles=editor,access
```


### References

- 📖 [Documentation](https://goteleport.com/docs/)
- 🐙 [GitHub (open source)](https://github.com/gravitational/teleport)
- 🆚 [VPN Alternative deep dive](https://goteleport.com/use-cases/vpn-bastion-alternative/)