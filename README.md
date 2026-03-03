# Ansible Linux Server Bootstrap & Hardening

This repository contains a comprehensive suite of Ansible playbooks and modular roles designed to automate the bootstrapping, network configuration, and security hardening of Linux servers. 

It fully supports **Debian-based** (Ubuntu, Debian) and **RedHat-based** (RHEL, CentOS, Fedora, Rocky, AlmaLinux) operating systems.

## 🚀 Features

### 1. Bootstrapping (`bootstrap.yml`)
* Verifies host connectivity and gracefully ignores unreachable hosts.
* Detects the OS family and configures the appropriate admin groups (`sudo` or `wheel`).
* Sets internal system hostnames and updates `/etc/hosts` to prevent DNS resolution warnings.
* Creates a dedicated automation user (`ansible01`) and configures passwordless sudo securely via `visudo`.
* Deploys the local SSH public key to the remote servers.

### 2. Network Configuration (`config_network.yml`)
* Safely changes static IP addresses on remote servers without breaking ongoing SSH connections.
* Uses **NetworkManager (`nmcli`)** for RedHat systems.
* Uses **Netplan** templates for Debian/Ubuntu systems.
* Processes servers one at a time (`serial: 1`) to prevent network-wide outages.

### 3. Comprehensive Security Hardening (`harden.yml`)
Executes a sequence of roles to secure the servers:
* **`system_updates`**: Updates all system packages to their latest versions.
* **`ssh_hardening`**: Disables root login, enforces key-based authentication, disables X11 forwarding, and restricts access to specific users.
* **`firewall`**: Installs and configures `firewalld` (RedHat) or `ufw` (Debian) with a default deny policy, ensuring SSH remains accessible.
* **`fail2ban`**: Installs intrusion prevention to monitor and ban repeated failed SSH login attempts.
* **`audit`**: Installs and enables `auditd` for comprehensive system activity logging.
* **`kernel_hardening`**: Applies secure `sysctl` parameters (disables IP forwarding, ignores ICMP broadcasts, prevents IP spoofing, and optionally disables IPv6).
* **`password_policy`**: Enforces strict password requirements (minimum length, complexity rules) via `pwquality`.
* **`service_hardening`**: Removes insecure packages (like `telnet` and `rsh`) and disables unused services (like `cups`, `bluetooth`, `avahi-daemon`).
* **`file_permissions`**: Sets strict, secure ownership and permissions on critical system files (e.g., `/etc/shadow`, `sshd_config`).
* **`auto_updates`**: Enables automatic security updates via `unattended-upgrades` (Debian) or `dnf-automatic` (RedHat).

## 📂 Repository Structure

```text
.
├── ansible.cfg                    # Main Ansible configuration (optimized for hardening)
├── harden.yml                     # Main playbook orchestrating all security roles
├── bootstrap/
│   ├── ansible.cfg                # Ansible config specifically for bootstrapping (prompts for passwords)
│   ├── bootstrap.yml              # Initial server setup playbook
│   ├── config_network.yml         # Safe IP change playbook
│   └── netplan.j2                 # Netplan template for Debian networking
├── inventory/
│   ├── Debian_invent              # Inventory list for Debian servers
│   ├── RedHat_invent              # Inventory list for RedHat servers
│   └── Variables                  # Global variables (gateway, DNS, subnet mask)
└── roles/                         # Modular tasks, handlers, and templates for hardening
    ├── audit/
    ├── auto_updates/
    ├── fail2ban/
    ├── file_permissions/
    ├── firewall/
    ├── kernel_hardening/
    ├── password_policy/
    ├── service_hardening/
    ├── ssh_hardening/
    └── system_updates/