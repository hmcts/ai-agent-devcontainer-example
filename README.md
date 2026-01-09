# AI Agent Development Container

A development container configuration designed to isolate agentic AI code assistants in a secure, controlled environment.

## Overview

This repository provides a devcontainer setup that creates a sandboxed environment for running AI coding agents like GitHub Copilot. The container includes multiple layers of security isolation:

- Network-level isolation using iptables firewall rules
- System call filtering using seccomp profiles
- Capability dropping with minimal re-addition
- Privilege escalation prevention (no-new-privileges)
- Resource limits (memory and CPU)
- Mandatory access control using AppArmor profiles (optional, disabled by default)

## Features

- **Network Isolation**: Firewall rules block access to non-essential domains
- **Seccomp Filtering**: Restricts available system calls to a safe baseline
- **Capability Dropping**: All capabilities dropped, only NET_ADMIN and NET_RAW re-added for firewall setup
- **No New Privileges**: Prevents privilege escalation via setuid/setgid binaries
- **Resource Limits**: Memory and CPU limits prevent runaway processes
- **AppArmor Confinement** (optional): Mandatory access control for file system and capability restrictions
- **Ubuntu Base Image**: Uses Microsoft's official devcontainer base image
- **Git Integration**: Pre-configured with Git for version control operations
- **VS Code Extensions**: Includes GitHub Copilot and Copilot Chat extensions

## Security Configuration

### Container Hardening

The container applies the following security measures via `runArgs`:

| Setting | Value | Purpose |
|---------|-------|---------|
| `--cap-drop=ALL` | Drop all capabilities | Minimise attack surface |
| `--cap-add=NET_ADMIN,NET_RAW` | Re-add specific caps | Required for iptables firewall |
| `--security-opt=no-new-privileges` | Prevent privilege escalation | Block setuid/setgid exploits |
| `--memory` | Memory limit | Prevent resource exhaustion |
| `--cpus` | CPU core limit | Prevent CPU exhaustion |

### Network Firewall

The container blocks access to specific domains that agents should not need. By default, the following domains are blocked:

| Domain | Reason |
|--------|--------|
| facebook.com | Social media |
| twitter.com | Social media |
| x.com | Social media |
| instagram.com | Social media |
| tiktok.com | Social media |
| reddit.com | Social media |
| linkedin.com | Social media |

All other outbound traffic is allowed. The firewall is configured via `setup-firewall.sh` which runs automatically when the container starts.

### Seccomp Profile

The seccomp profile (`seccomp-profile.json`) restricts system calls to a safe baseline. It uses a default-deny approach, explicitly allowing only the system calls needed for normal development operations.

**Blocked by default:**
- Kernel module operations
- Raw device access
- System reboot/shutdown
- Most privileged operations

### AppArmor Profile (Optional)

The AppArmor profile (`apparmor-profile`) provides mandatory access control. It is disabled by default but can be enabled for additional security.

**Protected resources:**
- `/etc/shadow`, `/etc/sudoers` - credential files
- `/boot` - boot configuration
- SSH keys and configuration
- Kernel module loading
- Raw disk device access

**Allowed operations:**
- Read/write to workspace and home directories
- Package manager operations
- Network socket operations (controlled by firewall)
- Standard development tools

## Requirements

- Docker Desktop or compatible container runtime
- VS Code with the Dev Containers extension
- Linux host with AppArmor support (only if enabling AppArmor)

## Usage

### Starting the Container

1. Clone this repository
2. Open the folder in VS Code
3. When prompted, click "Reopen in Container" or run the command:
   ```
   Dev Containers: Reopen in Container
   ```
4. Wait for the container to build and start
5. The firewall rules are applied automatically on container start

### Port Forwarding

Ports 3000 and 8080 are pre-configured for forwarding using `forwardPorts`. This uses localhost tunnelling which is more secure than Docker's `-p` flag.

To add more ports, edit `devcontainer.json`:

```json
{
  "forwardPorts": [3000, 8080, 5000],
  "portsAttributes": {
    "5000": {
      "label": "My Service"
    }
  }
}
```

### Enabling AppArmor (Optional)

To enable AppArmor for additional security:

1. Load the profile on your host:
   ```bash
   sudo .devcontainer/load-apparmor-profile.sh
   ```

2. Add the AppArmor security option to `runArgs` in `devcontainer.json`:
   ```json
   "--security-opt", "apparmor=agent-devcontainer"
   ```

3. Rebuild the container

Note: The AppArmor profile must be reloaded after each system reboot.

## Customization

### Modifying Resource Limits

Adjust `--memory` and `--cpus` in `devcontainer.json` based on your workload:

```json
"runArgs": [
  "--memory=4g",
  "--cpus=4"
]
```

### Modifying Blocked Domains

Edit the `BLOCKED_DOMAINS` array in `.devcontainer/setup-firewall.sh` to add or remove blocked domains:

```bash
BLOCKED_DOMAINS=(
    "facebook.com"
    "twitter.com"
    "example.com"    # Add new domains here
)
```

Rebuild the container for changes to take effect.

### Modifying Seccomp Profile

Edit `.devcontainer/seccomp-profile.json` to allow or deny specific system calls. The profile uses:
- `SCMP_ACT_ALLOW` - Allow the syscall
- `SCMP_ACT_ERRNO` - Block and return an error

### Modifying AppArmor Profile

Edit `.devcontainer/apparmor-profile` and reload:

```bash
sudo apparmor_parser -r .devcontainer/apparmor-profile
```

### Adding Features

Additional devcontainer features can be added in `.devcontainer/devcontainer.json`:

```json
"features": {
  "ghcr.io/devcontainers/features/node:1": {},
  "ghcr.io/devcontainers/features/python:1": {}
}
```

## File Structure

```
.
├── .devcontainer/
│   ├── devcontainer.json        # Container configuration
│   ├── Dockerfile               # Container image with security setup
│   ├── entrypoint.sh            # Runs firewall at container startup
│   ├── setup-firewall.sh        # Network firewall setup script
│   ├── seccomp-profile.json     # System call filter profile
│   ├── apparmor-profile         # AppArmor security profile (optional)
│   └── load-apparmor-profile.sh # Helper to load AppArmor profile
├── .gitignore                   # Git ignore file (excludes .env files)
└── README.md
```

## Troubleshooting

### Syscall blocked by seccomp

Check container logs for `SECCOMP` audit messages. Add the required syscall to `seccomp-profile.json`.

### Container fails to start with AppArmor error

If you've enabled AppArmor, ensure the profile is loaded (must be reloaded after each reboot):
```bash
sudo .devcontainer/load-apparmor-profile.sh
```

### Permission denied errors (with AppArmor enabled)

Check if AppArmor is blocking access. Review `/var/log/audit/audit.log` or `dmesg` for AppArmor denials.

### Resource limit errors

If processes are being killed due to memory limits, increase `--memory` in `devcontainer.json`.

## License

MIT
