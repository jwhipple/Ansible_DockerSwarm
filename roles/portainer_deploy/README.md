# Portainer Deploy Role

This Ansible role deploys Portainer with a dedicated IP address using macvlan networking on Docker Swarm.

## Overview

Portainer is deployed with:
- **Macvlan Network**: Direct network access with dedicated IP
- **Persistent Storage**: Data stored on shared NFS mount
- **High Availability**: Runs on manager nodes with automatic failover
- **Agent Architecture**: Distributed agents for multi-node management

## Network Configuration

### Macvlan Setup
- **Dedicated IP**: 10.103.37.5
- **Network Interface**: ens3 (physical interface on Docker hosts)
- **Subnet**: 10.103.37.0/24
- **Gateway**: 10.103.37.1

### Benefits of Macvlan
- Direct IP access without port mapping
- Better network performance
- Simplified firewall rules
- Professional network integration

## Access URLs

Once deployed, Portainer will be accessible at:
- **HTTPS**: https://10.103.37.5:9443
- **HTTP**: http://10.103.37.5:9000
- **Tunnel**: TCP 10.103.37.5:8000

## Variables

### Configurable Parameters

```yaml
# Portainer version
portainer_version: "latest"

# Data storage location
portainer_data: "/share/portainer_data"

# Macvlan network configuration
macvlan_interface: "ens3"
portainer_ip: "10.103.37.5"
network_subnet: "10.103.37.0/24"
network_gateway: "10.103.37.1"
ip_range: "10.103.37.5/32"
```

### Customization

To use a different IP or network configuration, update the variables in `vars/main.yaml`:

```yaml
# Example: Different IP address
portainer_ip: "10.103.37.10"
ip_range: "10.103.37.10/32"

# Example: Different subnet
network_subnet: "192.168.1.0/24"
network_gateway: "192.168.1.1"
```

## Architecture

```
┌─────────────────────────────────────────────┐
│              Docker Swarm Cluster          │
├─────────────────────────────────────────────┤
│  Manager Nodes (Portainer Eligible)        │
│  ├─ Portainer Service (Replicas: 1)        │
│  └─ Agent Service (Global)                 │
├─────────────────────────────────────────────┤
│  Worker Nodes                              │
│  └─ Agent Service (Global)                 │
├─────────────────────────────────────────────┤
│           Network Configuration             │
│  ┌─────────────────────────────────────────┐ │
│  │  Internal: agent_network (overlay)     │ │
│  │  - Portainer ←→ Agents Communication   │ │
│  └─────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────┐ │
│  │  External: portainer_macvlan           │ │
│  │  - Direct IP: 10.103.37.5             │ │
│  │  - Interface: ens3                     │ │
│  └─────────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
```

## Deployment Process

1. **Service Creation**: Docker stack deployed to swarm
2. **Network Creation**: Macvlan network created automatically
3. **IP Assignment**: Static IP assigned to Portainer container
4. **Agent Connection**: Agents connect to Portainer via overlay network
5. **Data Persistence**: Portainer data stored on NFS mount

## Prerequisites

- Docker Swarm cluster initialized and running
- NFS mount available at configured path
- Network interface (ens3) available on all nodes
- IP address (10.103.37.5) not in use on the network

## Troubleshooting

### Network Issues

```bash
# Check macvlan network creation
docker network ls | grep macvlan

# Inspect network configuration
docker network inspect portainer_portainer_macvlan

# Verify IP connectivity
ping 10.103.37.5
```

### Service Issues

```bash
# Check service status
docker service ls | grep portainer

# View service logs
docker service logs portainer_portainer
docker service logs portainer_agent

# Check service placement
docker service ps portainer_portainer
```

### Storage Issues

```bash
# Verify NFS mount
df -h | grep share

# Check permissions
ls -la /share/portainer_data
```

## Security Considerations

- Portainer has direct network access via macvlan
- Firewall rules still apply for backup access
- HTTPS is available on port 9443 for secure access
- Consider using reverse proxy for additional security

## Maintenance

### Updates
To update Portainer version, modify the `portainer_version` variable and redeploy.

### Backup
Portainer data is stored on NFS mount for automatic backup and high availability.

### Migration
If IP address needs to change, update variables and redeploy the stack.

## Compatibility

- Docker Swarm mode required
- Supports Docker Engine 20.10+
- Requires macvlan driver support
- Compatible with overlay networks for internal communication