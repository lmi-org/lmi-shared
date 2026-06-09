# LMI Project Plan

> **LetsMakeIt** — Production-portfolio full-stack platform
> On-premise, polyrepo, microservices architecture

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Architecture](#2-architecture)
3. [Repository Structure](#3-repository-structure)
4. [Git Workflow & Branch Strategy](#4-git-workflow--branch-strategy)
5. [GitHub Protection Rules](#5-github-protection-rules)
6. [Infrastructure](#6-infrastructure)
7. [Development Workflow](#7-development-workflow)
8. [Next Steps](#8-next-steps)

---

## 1. Project Overview

### Purpose
Production-ready portfolio project demonstrating:
- Full-stack development (FastAPI + React)
- Microservices architecture
- Infrastructure-as-Code (Ansible)
- Container orchestration (k3s / Kubernetes)
- Modern DevOps practices (CI/CD, GitOps)

### Domain
`lets-make-it.hu` — registered at Cloudflare

### Hosting
On-premise Proxmox server (laptop running Proxmox hypervisor)

### Tech Stack

| Layer | Technology |
|---|---|
| Backend | FastAPI (Python 3.14+) |
| Frontend | React + Vite + TypeScript + Tailwind CSS |
| Database | PostgreSQL 17 |
| Reverse Proxy | Nginx |
| Tunnel | Cloudflare Tunnel (cloudflared) |
| Container Runtime | Docker |
| Orchestration | k3s (lightweight Kubernetes) |
| Automation | Ansible |
| Networking | Cloudflare DNS + Tunnel |
| Auth | Custom JWT (access + refresh tokens) |

---

## 2. Architecture

### High-Level Flow

```
User's Browser
       │
       ▼
Cloudflare (lets-make-it.hu)
       │
       └── Cloudflare Tunnel (encrypted tunnel, no open ports)
               │
               ▼
        ┌──────────────────┐
        │  LXC: lmi-proxy   │
        │  ┌──────────────┐ │
        │  │ cloudflared   │ │  ← Tunnel endpoint
        │  │ Nginx         │ │  ← Reverse proxy, TLS, rate limiting
        │  └──────────────┘ │
        └────────┬─────────┘
                 │ routes to internal IPs
                 ▼
        ┌──────────────────┐
        │  LXC: k3s-master  │  ← Kubernetes control plane
        │  (etcd, API,      │
        │   scheduler)      │
        └──────────────────┘
                 │
                 ▼
        ┌──────────────────┐
        │  LXC: k3s-worker  │  ← Runs pods (containers)
        │  ┌──────────────┐ │
        │  │ auth-service  │ │  ← FastAPI pod
        │  │ frontend      │ │  ← React SPA pod
        │  │ Nginx Ingress │ │  ← Internal K8s ingress
        │  └──────────────┘ │
        └──────────────────┘

        ┌──────────────────┐
        │  LXC: lmi-db      │  ← PostgreSQL (standalone, not in K8s)
        └──────────────────┘
```

### LXC Layout on Proxmox

| LXC Name | Role | Software |
|---|---|---|
| `lmi-proxy` | Edge proxy | cloudflared, Nginx |
| `k3s-master` | K8s control plane | k3s server |
| `k3s-worker` | K8s worker nodes | k3s agent, pods |
| `lmi-db` | Database | PostgreSQL 17 |
| `lmi-monitoring` | Observability (future) | Prometheus, Grafana |

### Why PostgreSQL in its own LXC?
- Independent of Kubernetes — if K8s goes down, data is safe
- True microservices pattern: each service connects to a database via connection string
- Easier backups, upgrades, and maintenance

### Why multi-node k3s?
- Learn realistic Kubernetes: control plane vs worker separation
- Understand pod scheduling, node affinity, service networking
- More portable knowledge to cloud K8s (EKS, AKS, GKE)

---

## 3. Repository Structure

5 repositories under the `lmi-org` GitHub organization.

### 3.1 `lmi-auth-service`
**Stack:** FastAPI + PostgreSQL + JWT
**Purpose:** Authentication microservice
**Owns:** User registration, login, JWT tokens, sessions, profile management

```
lmi-auth-service/
├── app/
│   ├── __init__.py
│   ├── main.py                 # FastAPI app entry point
│   ├── config.py               # pydantic-settings
│   ├── database.py             # SQLAlchemy engine + session
│   ├── core/
│   │   ├── security.py         # bcrypt hashing, JWT encode/decode
│   │   ├── exceptions.py       # Custom exception classes
│   │   └── middleware.py       # Rate limiting, logging
│   ├── models/
│   │   ├── user.py             # User SQLAlchemy model
│   │   └── session.py          # Session tracking model
│   ├── schemas/
│   │   ├── user.py             # Pydantic schemas for user
│   │   └── auth.py             # Pydantic schemas for auth
│   ├── repositories/
│   │   ├── user_repository.py  # DB queries for users
│   │   └── session_repository.py # DB queries for sessions
│   ├── services/
│   │   ├── auth_service.py     # Business logic: register, login, etc.
│   │   ├── user_service.py     # Profile management
│   │   └── token_service.py    # JWT creation, refresh, rotation
│   └── api/
│       ├── deps.py             # FastAPI dependencies (get_db, get_current_user)
│       └── v1/
│           ├── auth.py         # /auth/ endpoints
│           └── users.py        # /users/ endpoints
├── tests/
│   ├── conftest.py             # Test fixtures
│   ├── factories.py            # Test data factories
│   └── test_auth.py            # Auth endpoint tests
├── alembic/                    # DB migrations (future)
├── pyproject.toml              # Python dependencies
├── Dockerfile                  # Container build
├── docker-compose.yml          # Local dev with PostgreSQL
├── .env.example
├── .gitignore
└── LEARN.md                    # Daily learning log
```

### 3.2 `lmi-frontend`
**Stack:** React + Vite + TypeScript + Tailwind CSS
**Purpose:** Web application (auth pages + future apps)

```
lmi-frontend/
├── src/
│   ├── main.tsx                # React entry point
│   ├── App.tsx                 # App shell + routing
│   ├── routes/
│   │   ├── pages/
│   │   │   ├── LoginPage.tsx
│   │   │   ├── RegisterPage.tsx
│   │   │   ├── DashboardPage.tsx
│   │   │   └── ProfilePage.tsx
│   │   └── ProtectedRoute.tsx  # Auth guard component
│   ├── components/
│   │   ├── ui/
│   │   │   ├── Button.tsx
│   │   │   ├── Input.tsx
│   │   │   └── Card.tsx
│   │   └── layout/
│   │       ├── PublicLayout.tsx
│   │       └── AuthLayout.tsx
│   ├── providers/
│   │   └── AuthProvider.tsx    # Auth state, token management
│   ├── services/
│   │   ├── api.ts              # Axios instance + interceptors
│   │   ├── auth.ts             # Auth API calls
│   │   └── users.ts            # User API calls
│   ├── hooks/
│   │   ├── useAuth.ts
│   │   └── useProfile.ts
│   └── types/
│       └── index.ts            # Shared TypeScript types
├── public/
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
├── Dockerfile
├── .dockerignore
├── .env.example
├── .gitignore
└── LEARN.md
```

### 3.3 `lmi-gateway`
**Stack:** Nginx configuration
**Purpose:** Edge reverse proxy configuration

```
lmi-gateway/
├── nginx/
│   ├── nginx.conf
│   ├── conf.d/
│   │   ├── upstreams.conf      # Backend service definitions
│   │   └── ssl.conf            # TLS/SSL configuration
│   ├── sites/
│   │   ├── api.lmi.hu.conf     # API subdomain routing
│   │   └── lmi.hu.conf         # Main domain routing
│   └── includes/
│       ├── headers.conf        # Security headers
│       ├── rate-limit.conf     # Rate limiting rules
│       └── security.conf       # General security config
├── Dockerfile
├── docker-compose.yml          # Local Nginx testing
├── .gitignore
└── LEARN.md
```

### 3.4 `lmi-infrastructure`
**Stack:** Ansible + Kubernetes manifests
**Purpose:** Automate everything — from bare Proxmox to running services

```
lmi-infrastructure/
├── ansible/
│   ├── ansible.cfg
│   ├── inventory/
│   │   ├── production/
│   │   │   ├── hosts.yml          # Proxmox host + LXCs
│   │   │   └── group_vars/
│   │   │       └── all.yml        # Shared variables (secrets via vault)
│   │   └── local/
│   │       └── hosts.yml          # Local dev machine
│   ├── playbooks/
│   │   ├── 01-proxmox.yml         # Create LXCs on Proxmox
│   │   ├── 02-base.yml           # Install base packages (Docker, etc.)
│   │   ├── 03-database.yml       # Deploy PostgreSQL LXC
│   │   ├── 04-k3s.yml            # Install k3s cluster
│   │   ├── 05-proxy.yml          # Deploy Nginx + cloudflared
│   │   ├── 06-deploy-apps.yml    # Apply K8s manifests to deploy services
│   │   └── 07-monitoring.yml     # Prometheus + Grafana (future)
│   └── roles/
│       ├── proxmox-lxc/           # LXC creation role
│       ├── postgresql/            # PostgreSQL installation
│       ├── k3s/                   # k3s installation (master + worker)
│       ├── nginx/                 # Nginx installation + config
│       ├── cloudflared/           # Cloudflare Tunnel setup
│       └── docker/                # Docker installation
├── k8s/
│   ├── base/
│   │   ├── auth-service/
│   │   │   ├── deployment.yaml
│   │   │   ├── service.yaml
│   │   │   └── configmap.yaml
│   │   ├── frontend/
│   │   │   ├── deployment.yaml
│   │   │   └── service.yaml
│   │   └── ingress.yaml
│   └── overlays/                   # Environment-specific overrides
│       ├── dev/
│       ├── staging/
│       └── prod/
├── scripts/
│   ├── setup-proxmox.sh
│   └── bootstrap-cluster.sh
├── secrets/                        # Ansible vault encrypted files
├── .gitignore
└── LEARN.md
```

### 3.5 `lmi-shared`
**Stack:** OpenAPI specs + TypeScript types + Markdown docs
**Purpose:** Single source of truth for API contracts and documentation

```
lmi-shared/
├── specs/
│   ├── openapi/
│   │   ├── auth-service.yaml      # Full OpenAPI 3.1 spec
│   │   └── index.yaml             # Combined spec entry point
│   └── asyncapi/
│       └── websocket.yaml         # WebSocket event specs
├── types/
│   ├── typescript/
│   │   ├── auth.ts                # Auto-generated TS types
│   │   └── user.ts
│   └── python/                    # Python stubs (reference only)
├── scripts/
│   ├── generate-types.sh          # OpenAPI → TypeScript generator
│   └── validate-spec.sh           # Spec validation
├── docs/
│   ├── PROJECT_PLAN.md            # This file
│   ├── architecture.md            # Detailed architecture docs
│   ├── getting-started.md         # New developer setup guide
│   └── api.md                     # API usage guide
├── .gitignore
└── README.md
```

---

## 4. Git Workflow & Branch Strategy

### Branches

| Branch | Purpose | Source | Deploy To |
|---|---|---|---|
| `main` | Production-ready code | PR from `staging` | Production |
| `staging` | Pre-release testing | PR from `dev` | Staging environment |
| `dev` | Active development | PR from feature branches | Dev environment |
| `feature/*` | Individual features | Branch off `dev` | — |
| `fix/*` | Bug fixes | Branch off `dev` | — |

### First-time Repository Setup

```bash
# After cloning an empty repo:
git checkout -b main
# Make first commit (e.g. README.md)
git add README.md && git commit -m "Initial commit"
git push origin main

# Create dev branch
git checkout -b dev main
git push origin dev

# From now on: always work off dev
git checkout dev
git checkout -b feature/your-feature
```

### Daily Workflow

```bash
# Start a new feature
git checkout dev
git pull origin dev
git checkout -b feature/add-login

# Work, commit, repeat
git add . && git commit -m "Add login endpoint"

# Push and open PR
git push origin feature/add-login
# → Open PR on GitHub: feature/add-login → dev
# → Merge via squash
```

### Commit Message Convention

```
type(scope): brief description

Examples:
feat(auth): add login endpoint with JWT token generation
fix(auth): handle expired refresh token gracefully
docs(readme): update setup instructions
chore(deps): update fastapi to 0.136.0
```

Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `style`

---

## 5. GitHub Protection Rules

### `main-protection` Ruleset

| Rule | Purpose |
|---|---|
| Require PR before merging | No direct pushes |
| Require 1 approval | Code review needed |
| Required status checks | CI must pass |
| Block force pushes | No history rewrites |
| Required linear history | Clean git log |
| Block branch creation/deletion | Branch is protected |

### `dev-protection` Ruleset

| Rule | Purpose |
|---|---|
| Require PR before merging | No direct pushes |
| Block force pushes | No accidents |

### `staging-protection` Ruleset

Same as `main-protection`.

### How to Apply (for future reference)

```bash
# Apply all rulesets to a repo via GitHub API:
gh api "repos/lmi-org/REPO_NAME/rulesets" --method POST \
  --header "Accept: application/vnd.github.v3+json" \
  --input - <<'EOF'
{ "name": "main-protection", "target": "branch", "enforcement": "active",
  "conditions": { "ref_name": { "include": ["refs/heads/main"] } },
  "rules": [
    {"type": "pull_request", "parameters": {"required_approving_review_count": 1}},
    {"type": "non_fast_forward"},
    {"type": "required_linear_history"}
  ]
}
EOF
```

---

## 6. Infrastructure

### Ansible (Configuration Management)

Ansible manages everything from bare-metal Proxmox to running services:

1. **Playbook 01 — proxmox.yml:** Creates LXCs on Proxmox via the Proxmox API
2. **Playbook 02 — base.yml:** Installs Docker, Python, certs, firewall rules
3. **Playbook 03 — database.yml:** Deploys PostgreSQL LXC, creates databases and users
4. **Playbook 04 — k3s.yml:** Installs k3s master and worker nodes, joins them
5. **Playbook 05 — proxy.yml:** Installs Nginx + cloudflared, configures routing
6. **Playbook 06 — deploy-apps.yml:** Applies K8s manifests to deploy auth-service + frontend
7. **Playbook 07 — monitoring.yml:** (Future) Prometheus + Grafana + Loki

### Kubernetes (k3s)

- **Distro:** k3s (lightweight, certified Kubernetes)
- **Setup:** Multi-node (1 master + 1+ workers)
- **Ingress:** Nginx Ingress Controller
- **Secrets:** Ansible vault, synced to K8s secrets
- **Storage:** Longhorn or local PVs for persistent data

### Networking Flow

```
User → lets-make-it.hu (Cloudflare DNS)
  → Cloudflare Tunnel
  → lmi-proxy LXC (cloudflared + Nginx)
  → k3s-worker LXC (NodePort service)
  → Pod (auth-service / frontend)
  → lmi-db LXC (PostgreSQL — direct connection from pods)
```

### Cloudflare Tunnel Setup (future)

```bash
# On lmi-proxy LXC:
cloudflared tunnel create lmi
cloudflared tunnel route dns lmi lets-make-it.hu
cloudflared tunnel run lmi
```

---

## 7. Development Workflow

### Local Development (Docker Compose)

Each service has its own `docker-compose.yml` for isolated development:

```bash
# Work on auth service
cd ~/projects/lmi-org/lmi-auth-service
docker compose up -d db          # Start PostgreSQL
uv run uvicorn app.main:app --reload --port 8001

# Work on frontend (separate terminal)
cd ~/projects/lmi-org/lmi-frontend
npm install
npm run dev                      # Vite dev server on :5173
```

### Integration Testing

```bash
# From workspace root, start everything:
cd ~/projects/lmi-org
docker compose -f lmi-auth-service/docker-compose.yml \
              -f lmi-frontend/docker-compose.yml up
```

### CI/CD Pipeline (Future — GitHub Actions)

Each repo will have CI that runs on PR to `dev`:

- **lint:** Ruff (Python) / ESLint (JS)
- **test:** pytest (backend) / Vitest (frontend)
- **build:** Docker image build
- **security:** Trivy scan, Dependabot alerts
- **deploy:** Ansible playbook triggers (on merge to `main`)

---

## 8. Next Steps

### Phase 1: Scaffold (current)
- [x] Create GitHub org (lmi-org)
- [x] Create 5 repos
- [x] Set branch protection rules
- [ ] Create `dev` branches in each repo
- [ ] Scaffold each repo with project skeleton
- [ ] Push initial commits

### Phase 2: Auth Service
- [ ] Set up FastAPI project with pyproject.toml
- [ ] Database models (User, Session)
- [ ] Auth endpoints (register, login, refresh, logout)
- [ ] JWT with refresh token rotation
- [ ] Tests

### Phase 3: Frontend
- [ ] React + Vite project setup
- [ ] Login/Register pages
- [ ] Token management
- [ ] Auth provider + protected routes

### Phase 4: Docker + Local Dev
- [ ] Dockerfiles for each service
- [ ] Docker Compose for local integration
- [ ] Shared network configuration

### Phase 5: Ansible + Proxmox
- [ ] Ansible inventory and playbooks
- [ ] LXC provisioning
- [ ] k3s cluster setup
- [ ] Nginx + cloudflared deployment

### Phase 6: CI/CD
- [ ] GitHub Actions workflows
- [ ] Automated testing
- [ ] Automated deployment via Ansible

### Phase 7: Polish
- [ ] Monitoring (Prometheus/Grafana)
- [ ] Backup strategy
- [ ] Load testing
- [ ] Documentation
