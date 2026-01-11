# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-09-21

### Added
- Initial release of Docker Swarm Ansible deployment project
- Complete Docker Swarm cluster automation (3 managers + 2 workers)
- Automatic Docker CE installation and configuration
- NFS shared storage mounting on all nodes
- Firewall configuration for Docker Swarm ports
- Portainer web management interface deployment
- High availability setup with manager failover
- Comprehensive documentation and usage examples
- Role-based architecture for modularity
- Support for Rocky Linux 10

### Security
- Automatic firewall configuration for required Docker Swarm ports
- SSH key-based authentication requirements
- Least-privilege access implementation

### Infrastructure
- 5-node cluster architecture
- Automatic token generation and distribution
- Idempotent playbook execution
- Tag-based deployment options

## [Unreleased]

### Changed
- Docker package installation now retries up to 3 times with 90-second delays to handle transient mirror failures

### Fixed
- Macvlan config-only network now created on all swarm nodes instead of only manager1
  - Fixes "configuration network does not exist" errors when services are scheduled on other nodes
- Portainer API authentication now retries on failure with configurable delay
- Portainer now uses docker.sock directly instead of TCP connection to agent
- Added DNF cache cleanup before package updates to fix stale mirror metadata errors
- Fixed worker and manager swarm join roles to use delegate_to for token retrieval
  - Resolves undefined variable errors when joining nodes to the swarm

### Added
- Automatic Docker Swarm endpoint creation in Portainer when none exists
- Macvlan network configuration documentation in NETWORK_CONFIG.md

### Planned
- Support for additional Linux distributions
- SSL/TLS configuration for Portainer
- Monitoring stack integration (Prometheus/Grafana)
- Backup and restore procedures
- CI/CD pipeline integration

## [1.1.0] - 2026-01-10

### Added
- Graceful authentication failure handling in `portainer_api_bootstrap` role
- Automatic fallback to direct docker deploy when Portainer API is unavailable
- Password field support for Portainer API key creation (required by newer Portainer versions)

### Changed
- `portainer_api_bootstrap` role now uses block/rescue pattern for error handling
- Authentication failures now display a warning instead of failing the playbook
- `nginx_proxy_manager` role now checks for `portainer_endpoint_id` before using Portainer API
- JWT is now always stored for the current session regardless of API key creation status

### Fixed
- Fixed undefined variable error when `portainer_stacks` task is skipped
- Fixed playbook failure when Portainer has no configured endpoints
- Fixed API key creation failure due to missing password field