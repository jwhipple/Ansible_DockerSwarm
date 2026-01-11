# Configure Firewall Role

This Ansible role configures firewall settings for Docker Swarm deployment on Rocky Linux systems using firewalld.

## Purpose

Opens the required ports for Docker Swarm cluster and Portainer management:

### Docker Swarm Ports
- **2377/tcp**: Docker Swarm management port (cluster management)
- **7946/tcp**: Docker Swarm node communication (TCP)
- **7946/udp**: Docker Swarm node communication (UDP)
- **4789/udp**: Docker Swarm overlay network traffic (VXLAN)

### Portainer Management Ports
- **9443/tcp**: Portainer HTTPS interface
- **9000/tcp**: Portainer HTTP interface
- **8000/tcp**: Portainer tunnel port

**Note**: When Portainer is configured with macvlan networking (dedicated IP), these ports are opened for backup access and troubleshooting. Portainer will be directly accessible via its assigned IP address (10.103.37.5).

## Features

- **Idempotent**: Can be run multiple times without issues
- **Conditional**: Only configures firewall if firewalld is active
- **Permanent**: Rules persist across reboots
- **Immediate**: Rules are applied instantly without restart

## Usage

This role is automatically included in the main `site.yaml` playbook and runs before Docker Swarm initialization.

### Manual Execution

To run just the firewall configuration:

```bash
ansible-playbook site.yaml --tags "configure_firewall"
```

### Testing

To test the role on specific hosts:

```bash
ansible-playbook site.yaml --tags "configure_firewall" --limit manager1
```

## Requirements

- Target systems must have firewalld installed
- Requires elevated privileges (become: true)
- Requires ansible.posix collection for firewalld module

## Variables

The role uses predefined port configurations defined in `vars/main.yml`.

## Tags

- `configure_firewall`
- `firewall`

## Dependencies

This role should run after Docker installation but before Docker Swarm initialization.

## Compatibility

- Rocky Linux 10
- Other RHEL-based distributions with firewalld
