# Docker Swarm Deployment with Ansible

This project automates the deployment of a complete Docker Swarm cluster on Rocky Linux 10 using Ansible. It sets up a high-availability Docker Swarm environment with shared NFS storage, Portainer management interface, and Nginx Proxy Manager for reverse proxy and SSL management.

## Architecture Overview

### Infrastructure Components

- **Docker Swarm Cluster**: 5-node cluster with high availability
  - **3 Manager Nodes**: Provide cluster management and fault tolerance
  - **2 Worker Nodes**: Run application workloads
- **NFS Storage**: Shared storage with optimized mounting across all nodes
- **Management Services**:
  - **Portainer**: Web-based Docker management (ports 9000, 9443)
  - **Nginx Proxy Manager**: Reverse proxy and SSL management (ports 80, 81, 443) with macvlan networking for a dedicated IP
- **Network Configuration**: Configurable MTU for NFS optimization, macvlan network for NPM
- **Firewall Configuration**: Automatic firewall setup for Docker Swarm ports

### Network Layout

```
┌─────────────────────────────────────────────────────────────┐
│                    Docker Swarm Cluster                    │
├─────────────────────────────────────────────────────────────┤
│  Managers (HA)           │  Workers                        │
│  ├─ manager1 (Leader)    │  ├─ worker1                     │
│  ├─ manager2 (Reachable) │  └─ worker2                     │
│  └─ manager3 (Reachable) │                                 │
├─────────────────────────────────────────────────────────────┤
│                      NFS Storage                           │
│               Mounted at: /share on all nodes              │
├─────────────────────────────────────────────────────────────┤
│  Management Services:                                      │
│  ├─ Portainer: https://<manager1_ip>:9443                  │
│  └─ Nginx Proxy Manager: http://<nginx_proxy_ip>:81       │
└─────────────────────────────────────────────────────────────┘
```

## Requirements

### System Requirements

- **Target OS**: Rocky Linux 10
- **Minimum Nodes**: 5 systems (3 managers + 2 workers)
- **Network**: All nodes must be accessible via SSH
- **Storage**: NFS server accessible to all nodes

### Control Machine Requirements

- **Ansible**: Version 2.15 or higher
- **Python**: Version 3.8 or higher
- **SSH Access**: Key-based authentication to all target hosts
- **Collections**: Required Ansible collections (automatically installed)

#### Required Ansible Collections

The following collections must be installed on the Ansible control machine:

- `ansible.utils` - Utility functions and filters
- `community.general` - General community modules
- `ansible.posix` - POSIX-specific modules
- `community.docker` - Docker management modules (required for stack deployment)

**Installation Command:**
```bash
# Install all required collections from requirements file
ansible-galaxy collection install -r collections/requirements.yaml

# Or install individually:
ansible-galaxy collection install ansible.utils community.general ansible.posix community.docker
```

### Network Requirements

The network MTU is configurable via the `network_mtu` variable in `env.yaml`. Set this value appropriately for your NFS server connectivity.

For detailed network configuration and troubleshooting, see: [`NETWORK_CONFIG.md`](NETWORK_CONFIG.md)

### Network Ports

The playbook automatically configures these Docker Swarm ports:

| Port | Protocol | Purpose |
|------|----------|---------|
| 2377 | TCP | Docker Swarm management |
| 7946 | TCP/UDP | Node communication |
| 4789 | UDP | Overlay network traffic |
| 9000 | TCP | Portainer HTTP interface |
| 9443 | TCP | Portainer HTTPS interface |
| 8000 | TCP | Portainer tunnel |

## Quick Start

### 1. Clone and Setup

```bash
git clone <repository-url>
cd DockerSwarm
```

### 2. Install Required Collections

**IMPORTANT**: This step must be completed before running the playbook, or you will encounter module resolution errors.

```bash
ansible-galaxy collection install -r collections/requirements.yaml
```

**Verify Installation:**
```bash
# Verify community.docker collection is installed
ansible-galaxy collection list | grep community.docker
```

### 3. Configure Environment Variables

Create an `env.yaml` file in the project root with your environment-specific settings. This file contains all IPs, credentials, and configuration values.

**Location**: `DockerSwarm/env.yaml`

```yaml
# ===========================================
# Docker Swarm Environment Configuration
# ===========================================
# This file contains all environment-specific variables.
# NOTE: This file is excluded from git via .gitignore

# --- Host IPs ---
manager1_ip: "10.0.1.11"
manager2_ip: "10.0.1.12"
manager3_ip: "10.0.1.13"
worker1_ip: "10.0.1.21"
worker2_ip: "10.0.1.22"

# --- Nginx Proxy Manager Network (Macvlan) ---
# Single IP assigned to NPM on the macvlan network
nginx_proxy_ip: "10.0.1.10"
nginx_proxy_subnet: "10.0.1.0/24"
nginx_proxy_gateway: "10.0.1.1"

# --- NFS Storage ---
nfs_server: "10.0.1.5"
nfs_share: "/mnt/storage/docker"
mount_point: "/share"
nfs_mount_options: "vers=3,proto=tcp,nolock,nconnect=8"

# --- Nginx Proxy Manager Admin ---
# Initial admin credentials (only used on first deployment)
npm_admin_email: "admin@example.com"
npm_admin_password: "your_secure_npm_password"

# --- Database Credentials (Nginx Proxy Manager) ---
db_name: "npm_db"
db_user: "npm"
db_password: "your_secure_password_here"
db_root_password: "your_root_password_here"

# --- Portainer ---
# Edition: "ce" for Community Edition (free), "ee" for Enterprise Edition (requires license)
portainer_edition: "ce"
portainer_version: "latest"
portainer_trusted_origins: "http://portainer.example.com,https://portainer.example.com"
portainer_admin_password: "your_secure_admin_password"
portainer_api_key_description: "ansible-automation"

# --- Network MTU (for NFS optimization) ---
# Set to 1500 for standard, or 8000+ for jumbo frames if supported
network_mtu: 1500
```

The inventory file (`inventory/inventory.yaml`) references these variables automatically:

```yaml
all:
  children:
    managers:
      hosts:
        manager1:
          ansible_host: "{{ manager1_ip }}"
        manager2:
          ansible_host: "{{ manager2_ip }}"
        manager3:
          ansible_host: "{{ manager3_ip }}"
    workers:
      hosts:
        worker1:
          ansible_host: "{{ worker1_ip }}"
        worker2:
          ansible_host: "{{ worker2_ip }}"
```

### 4. Deploy the Cluster

```bash
# Test connectivity
ansible all -i inventory/inventory.yaml -m ping

# Deploy complete infrastructure
ansible-playbook site.yaml
```

## Detailed Usage

### Pre-deployment Validation

```bash
# Validate inventory configuration
ansible-inventory -i inventory/inventory.yaml --list

# Check connectivity to all hosts
ansible all -i inventory/inventory.yaml -m ping

# Run syntax check
ansible-playbook site.yaml --syntax-check

# Perform dry run
ansible-playbook site.yaml --check
```

### Deployment Options

```bash
# Full deployment
ansible-playbook site.yaml

# Deploy with verbose output
ansible-playbook site.yaml -vvv

# Deploy specific components
ansible-playbook site.yaml --tags "docker_install"
ansible-playbook site.yaml --tags "configure_firewall"
ansible-playbook site.yaml --tags "portainer_deploy"

# Deploy to specific host groups
ansible-playbook site.yaml --limit managers
ansible-playbook site.yaml --limit workers
```

### Post-deployment Verification

```bash
# Check Docker Swarm status
ansible managers -i inventory/inventory.yaml -m command -a "docker node ls"

# Verify Portainer deployment
ansible managers[0] -i inventory/inventory.yaml -m command -a "docker service ls"

# Check NFS mounts
ansible all -i inventory/inventory.yaml -m command -a "df -h | grep nfs"
```

## Roles Overview

### Core Roles

| Role | Purpose | Description |
|------|---------|-------------|
| `docker_install` | Docker Setup | Installs Docker CE and configures daemon |
| `configure_network` | Network | Configures network MTU for NFS optimization |
| `mount_nfs` | Storage | Mounts NFS shares on all nodes |
| `configure_firewall` | Security | Opens required Docker Swarm ports |
| `init_docker_swarm` | Cluster Init | Initializes swarm on first manager |
| `manager_join_docker_swarm` | HA Setup | Joins additional managers |
| `worker_join_docker_swarm` | Scaling | Joins worker nodes |
| `portainer_deploy` | Management | Deploys Portainer stack (CE or EE) |
| `portainer_api_bootstrap` | API Setup | Initializes Portainer admin and creates API key (handles auth failures gracefully) |
| `nginx_proxy_manager` | Reverse Proxy | Deploys NPM via Portainer API with macvlan networking (falls back to direct docker deploy) |

### Role Execution Order

1. **Infrastructure Setup**: `docker_install`, `configure_network`, `mount_nfs`, `configure_firewall`
2. **Swarm Initialization**: `init_docker_swarm`
3. **Node Joining**: `manager_join_docker_swarm`, `worker_join_docker_swarm`
4. **Portainer Deployment**: `portainer_deploy` (direct docker deploy)
5. **Portainer API Bootstrap**: `portainer_api_bootstrap` (initialize admin, create API key)
6. **Service Deployment via API**: `nginx_proxy_manager` (deployed via Portainer API)

### Portainer Edition

You can choose between Portainer Community Edition (CE) and Enterprise Edition (EE):

| Edition | Variable Value | Description |
|---------|----------------|-------------|
| Community (CE) | `portainer_edition: "ce"` | Free, open-source version with core features |
| Enterprise (EE) | `portainer_edition: "ee"` | Paid version with advanced features, requires license |

Set in `env.yaml`:
```yaml
portainer_edition: "ce"  # or "ee" for Enterprise
```

### Portainer API-Based Deployment

This playbook uses the Portainer API to deploy stacks (like Nginx Proxy Manager), making them "managed" stacks in Portainer. This provides:

- **Full visibility**: Stacks appear in Portainer's Stacks view
- **Easy management**: Edit, update, or delete stacks directly from Portainer UI
- **Version control**: Portainer tracks stack file versions

**How it works:**
1. Portainer is deployed directly via `docker stack deploy` (bootstrap phase)
2. The `portainer_api_bootstrap` role initializes the admin user and creates an API key
3. Subsequent stacks (NPM, etc.) are deployed via the Portainer API

**Graceful Failure Handling:**
The playbook is designed to be idempotent and handles common failure scenarios gracefully:

- **Authentication failures**: If Portainer authentication fails (e.g., password mismatch with existing installation), the playbook continues with a warning and falls back to direct docker deployment
- **Missing endpoints**: If Portainer has no configured endpoints, stack deployments fall back to direct docker commands
- **Re-runs safe**: The playbook can be run multiple times without errors, even if Portainer was previously initialized with different credentials

**Note:** Portainer itself will appear as "unmanaged" since it's the bootstrap component.

## Configuration

### Environment Configuration (env.yaml)

All environment-specific variables are centralized in `env.yaml` at the project root. This file is:
- Automatically symlinked to `group_vars/all/env.yaml` when the playbook runs
- Excluded from git via `.gitignore` for security
- The single source of truth for IPs, credentials, and environment settings

See the [Quick Start](#3-configure-environment-variables) section for a complete example.

### Variable Customization

- **Environment Variables**: `env.yaml` (main configuration file)
- **Global Static Variables**: `inventory/group_vars/all.yaml` (connection settings, paths)
- **Manager Variables**: `group_vars/managers.yaml` (if needed)
- **Worker Variables**: `group_vars/workers.yaml` (if needed)
- **Host Variables**: `host_vars/hostname.yaml` (if needed)

### Nginx Proxy Manager Network Configuration

For containers that will be proxied by Nginx Proxy Manager, they must be connected to the NPM network to enable container name resolution:

```yaml
# In your docker-compose.yaml or stack file
services:
  your-service:
    # ... service configuration ...
    networks:
      - default
      - nginx-proxy-manager_npm_network  # Required for NPM container name resolution

networks:
  nginx-proxy-manager_npm_network:
    external: true
```

**Benefits:**
- NPM can resolve containers by namespace (e.g., `stack-name_service-name:8080`)
- No need to hardcode IP addresses in proxy configuration
- Automatic service discovery within Docker Swarm
- Resilient to container IP changes

**Docker Swarm Service Naming:**
In Docker Swarm, services are named using the format: `{stack-name}_{service-name}`

**Proxy Target Examples:**
- Portainer: `portainer_portainer:9000` (stack: portainer, service: portainer)
- Custom app: `myapp_web-server:8080` (stack: myapp, service: web-server)
- Database: `database_mysql:3306` (stack: database, service: mysql)

**Finding Service Names:**
```bash
# List all services with their full names
docker service ls

# Example output:
# NAME                                      MODE         REPLICAS
# portainer_portainer                       replicated   1/1
# nginx-proxy-manager_nginx_proxy_manager   replicated   1/1
```

## Troubleshooting

### Common Issues

**Collection/Module Issues**
```bash
# Error: "couldn't resolve module/action 'community.docker.docker_stack'"
# Solution: Install missing collections
ansible-galaxy collection install -r collections/requirements.yaml

# Force reinstall if collections are corrupted
ansible-galaxy collection install -r collections/requirements.yaml --force

# List installed collections
ansible-galaxy collection list
```

**Connectivity Issues**
```bash
# Test SSH connectivity
ansible all -i inventory/inventory.yaml -m ping

# Check firewall status
ansible all -i inventory/inventory.yaml -m command -a "systemctl status firewalld"
```

**Docker Swarm Issues**
```bash
# Check swarm status on managers
ansible managers -i inventory/inventory.yaml -m command -a "docker info | grep Swarm"

# View swarm logs
ansible managers -i inventory/inventory.yaml -m command -a "journalctl -u docker -n 50"
```

**NFS Mount Issues**
```bash
# Test NFS connectivity to the NFS Server (replace with your nfs_server IP)
ansible all -i inventory/inventory.yaml -m command -a "showmount -e <nfs_server_ip>"

# Check mount status
ansible all -i inventory/inventory.yaml -m command -a "mount | grep nfs"

# Verify MTU settings (critical for NFS performance)
ansible all -i inventory/inventory.yaml -m shell -a "ip link show | grep mtu"
```

**Nginx Proxy Manager Issues**
```bash
# NPM cannot resolve service names
# Solution 1: Ensure target services are on NPM network
docker service inspect stack-name_service-name | grep -A 10 "Networks"

# Solution 2: Use correct service namespace format
# Correct:   portainer_portainer:9000
# Incorrect: portainer:9000
docker service ls  # Shows full service names with namespace

# List available networks
docker network ls | grep npm

# Check if NPM network exists
docker network inspect nginx-proxy-manager_npm_network

# Test connectivity from NPM container
docker exec -it $(docker ps -q -f name=nginx-proxy-manager_nginx_proxy_manager) \
  nslookup portainer_portainer
```

**Network/Storage Performance Issues**
For detailed network troubleshooting including MTU configuration, NFS optimization, and storage connectivity issues, see [`NETWORK_CONFIG.md`](NETWORK_CONFIG.md).

### Log Analysis

```bash
# View Ansible execution logs
ansible-playbook site.yaml -vvv

# Check specific role execution
ansible-playbook site.yaml --tags "role_name" -v
```

## Security Considerations

- `env.yaml` contains sensitive credentials and is excluded from git via `.gitignore`
- Uses firewalld to secure Docker Swarm ports
- Implements proper SSH key-based authentication
- Follows least-privilege access principles
- NFS security depends on your NFS server configuration

## Project Structure

```
DockerSwarm/
├── README.md                 # This file
├── NETWORK_CONFIG.md         # Network configuration and troubleshooting
├── site.yaml                 # Main playbook
├── ansible.cfg               # Ansible configuration
├── env.yaml                  # Environment variables (create from example, git-ignored)
├── inventory/
│   ├── inventory.yaml        # Host inventory (references env.yaml variables)
│   └── group_vars/
│       └── all.yaml          # Static global variables (connection settings)
├── group_vars/
│   └── all/                  # Auto-created, contains symlink to env.yaml
├── collections/
│   └── requirements.yaml     # Ansible collection dependencies
└── roles/
    ├── docker_install/       # Docker CE installation
    ├── configure_network/    # Network MTU configuration
    ├── mount_nfs/            # NFS share mounting
    ├── configure_firewall/   # Firewall port configuration
    ├── init_docker_swarm/    # Swarm cluster initialization
    ├── manager_join_docker_swarm/  # Manager node joining
    ├── worker_join_docker_swarm/   # Worker node joining
    ├── portainer_deploy/     # Portainer stack deployment (CE or EE)
    ├── portainer_api_bootstrap/  # Portainer API initialization
    └── nginx_proxy_manager/  # NPM deployment via Portainer API
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Test changes thoroughly
4. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For issues and questions:
1. Check the troubleshooting section above
2. Review Ansible and Docker Swarm documentation
3. Open an issue in the project repository

## Roadmap

- [ ] Add support for additional Linux distributions
- [ ] Implement SSL/TLS configuration for Portainer
- [ ] Add monitoring stack (Prometheus/Grafana)
- [ ] Implement backup and restore procedures
- [ ] Add CI/CD pipeline integration