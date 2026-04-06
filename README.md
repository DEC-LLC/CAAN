# CAAN System Tools

<div align="center">

```
  ██████╗ █████╗  █████╗ ███╗   ██╗
 ██╔════╝██╔══██╗██╔══██╗████╗  ██║
 ██║     ███████║███████║██╔██╗ ██║
 ██║     ██╔══██║██╔══██║██║╚██╗██║
 ╚██████╗██║  ██║██║  ██║██║ ╚████║
  ╚═════╝╚═╝  ╚═╝╚═╝  ╚═╝╚═╝  ╚═══╝
```

**System Tools for Configuration and Automation of Advanced Networking**

*Professional infrastructure toolkit for enterprise Linux network management*

[![Version](https://img.shields.io/badge/version-0.6.0-blue.svg)](https://github.com/DEC-LLC/CAAN/releases)
[![License](https://img.shields.io/badge/license-Apache%202.0-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Linux-lightgrey.svg)](https://github.com/DEC-LLC/CAAN)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

[![Test Suite](https://github.com/DEC-LLC/CAAN/workflows/Test%20Suite/badge.svg)](https://github.com/DEC-LLC/CAAN/actions/workflows/test-suite.yml)
[![ShellCheck](https://github.com/DEC-LLC/CAAN/workflows/ShellCheck/badge.svg)](https://github.com/DEC-LLC/CAAN/actions/workflows/shellcheck.yml)
[![Documentation](https://github.com/DEC-LLC/CAAN/workflows/Documentation%20Validation/badge.svg)](https://github.com/DEC-LLC/CAAN/actions/workflows/docs-validation.yml)

[Features](#-features) • [Quick Start](#-quick-start) • [Tools](#-tool-suite) • [Documentation](#-documentation) • [Contributing](#-contributing) • [Community](#-community)

</div>

---

## What is CAAN?

**CAAN System Tools** is a comprehensive, open-source toolkit for advanced Linux network configuration and automation. Born from enterprise consulting experience, CAAN provides intelligent, safe, and auditable workflows for complex network infrastructure tasks that traditionally require deep networking expertise.

### The CAAN Philosophy

- **Safety First**: Dry-run by default, automatic backups, one-command rollback
- **Intelligence**: Hardware-aware recommendations, validation at every step
- **Transparency**: Complete audit trails, detailed logging, plan-before-execute
- **Accessibility**: CLI, GUI, and TUI modes for every environment
- **Community**: Open-source, welcoming contributions, comprehensive documentation

### What Problems Does CAAN Solve?

Modern data centers and enterprise infrastructure demand:
- **High Availability**: Link aggregation with automatic failover
- **Performance**: Load balancing across multiple network links
- **Complexity Management**: VLANs, dual-stack IPv4/IPv6, SDN topologies
- **Safety**: Changes must be reversible, testable, and auditable
- **Automation**: Scriptable workflows for Infrastructure-as-Code

CAAN transforms these challenges from error-prone manual configurations into guided, tested, production-ready workflows.

---

## Tool Suite

### nm-bond-wizard (Production Ready)

**NetworkManager-based bonding and VLAN configuration wizard**

Current Version: **v0.4.5** (February 2026)

<details>
<summary><b>Key Features</b></summary>

#### Bond Modes
- **802.3ad (LACP)** - IEEE standard link aggregation with switch support
- **active-backup** - Primary/failover configuration for high availability
- **balance-xor** - Transmit load balancing based on source/destination
- **balance-tlb** - Adaptive transmit load balancing
- **balance-alb** - Adaptive load balancing (transmit and receive)

#### User Interfaces
- **CLI Mode** - Command-line for automation and scripts
- **Zenity GUI** - Graphical interface for desktop environments
- **TUI Mode** - ncurses terminal UI using dialog/whiptail

#### Network Configuration
- **VLAN Support** - Multiple tagged VLANs per bond with independent IP configuration
- **Dual-Stack Networking** - IPv4-only, IPv6-only, or simultaneous dual-stack
- **Flexible Addressing** - DHCP, static IPs, IPv6 SLAAC/DHCPv6, ULA addressing

#### Safety Features
- **Dry-Run by Default** - Shows planned changes without applying them
- **Automatic Backups** - Timestamped NetworkManager configuration backups
- **One-Command Rollback** - Instant recovery from configuration issues
- **Input Validation** - Multi-layer validation prevents invalid configurations
- **Comprehensive Logging** - Full audit trail with timestamps

#### Intelligent Capabilities
- **Hardware Detection** - Automatic discovery of network interfaces
- **Capability Analysis** - Reports link speeds, duplex, vendor information
- **Mode Recommendations** - Suggests optimal bond mode based on hardware
- **Interface Validation** - Ensures interfaces are available and compatible

</details>

**Quick Start:**
```bash
# Interactive wizard (dry-run)
sudo ./bonding-wizrd/nm-bond-wizard-0.4.5.sh

# Create bond with confirmation
sudo ./bonding-wizrd/nm-bond-wizard-0.4.5.sh --apply

# Command-line mode
sudo ./bonding-wizrd/nm-bond-wizard-0.4.5.sh \
  -i enp1s0,enp2s0 -b bond0 --mode active-backup --apply
```

---

### ovs-wizard (Beta)

**Open vSwitch configuration wizard for software-defined networking**

Current Version: **v0.2.0** (February 2026)

<details>
<summary><b>Key Features</b></summary>

#### Core Capabilities
- **Bridge Management** - Create, configure, and manage OVS bridges
- **Port Configuration** - Physical ports, internal ports, patch ports
- **Bond Support** - LACP, balance-slb, balance-tcp bonding modes
- **VLAN Management** - Access ports, trunk ports, VLAN filtering

#### Advanced Features
- **Tunnel Interfaces** - GRE, VXLAN, Geneve support (coming soon)
- **QoS Configuration** - Rate limiting, traffic shaping
- **Port Mirroring** - SPAN, RSPAN, ERSPAN (planned)
- **OpenFlow** - Controller integration (planned)

#### Safety & Reliability
- **Dry-Run Mode** - Preview all changes before applying
- **Configuration Backup** - Automatic snapshots with rollback
- **Validation** - Multi-layer validation of all inputs
- **Audit Trail** - Complete logging of all operations

#### User Experience
- **Multi-UI Support** - CLI, GUI (Zenity), TUI (dialog)
- **Hardware Detection** - Automatic interface discovery
- **Template System** - Pre-built configuration templates
- **Interactive Prompts** - Guided configuration workflows

</details>

**Quick Start:**
```bash
# Interactive wizard (dry-run)
sudo ./ovs-wizrd/ovs-wizard-0.2.0.sh

# Create bridge with ports
sudo ./ovs-wizrd/ovs-wizard-0.2.0.sh \
  --bridge br0 --ports eth0,eth1 --apply
```

---

### Web Management Interface (Development)

**Flask-based web UI for centralized network management**

Status: **Active Development**

<details>
<summary><b>Planned Features</b></summary>

#### Dashboard
- Real-time network status monitoring
- Interface health and statistics
- Bond/bridge configuration overview
- Alert and notification system

#### Configuration Management
- Web-based wizard workflows
- Template library and deployment
- Bulk operations across multiple nodes
- Configuration versioning and rollback

#### Multi-Node Support
- Centralized management of multiple servers
- Remote agent communication (SSH/API)
- Distributed configuration deployment
- Topology visualization

#### Security
- Role-based access control (RBAC)
- Audit logging and compliance
- API authentication and authorization
- Secure credential management

</details>

---

### Validation Library

**Multi-layer input validation for network configurations**

Status: **v1.0.0** (Stable)

<details>
<summary><b>Validation Layers</b></summary>

#### Layer 1: Syntax Validation
- Character set validation (alphanumeric, hyphens, underscores)
- Length constraints
- Format verification

#### Layer 2: Semantic Validation
- IPv4/IPv6 address format and range checking
- VLAN ID range validation (1-4094)
- MAC address format validation
- Network prefix validation

#### Layer 3: System Validation
- Interface existence and availability
- NetworkManager/OVS service status
- Kernel module availability
- Permission and capability checks

#### Layer 4: Configuration Validation
- Bond mode compatibility
- VLAN conflict detection
- IP address uniqueness
- Interface already-configured checks

#### Layer 5: Hardware Validation
- Interface capability detection
- Link state verification
- Speed/duplex compatibility
- Driver and firmware checks

</details>

**Usage:**
```bash
# Standalone validation
source lib/validation_lib.sh

validate_ipv4 "192.168.1.100"
validate_interface_available "eth0"
validate_vlan_id 100
```

---

### Lab Environment

**Automated testing infrastructure with Podman and Open vSwitch**

<details>
<summary><b>Lab Features</b></summary>

#### Environment Types
- **Single-node lab** - Basic NetworkManager testing
- **Multi-node lab** - Complex topologies with OVS
- **Portable lab** - Reproducible environment via containers
- **CI/CD integration** - Automated testing in GitHub Actions

#### Capabilities
- **Fast deployment** - 30-60 seconds to full lab
- **Quick reset** - 5 seconds to clean slate
- **Isolated testing** - No impact on host networking
- **Hardware simulation** - Multiple interfaces via veth pairs
- **LACP testing** - OVS configured as LACP-capable switch

#### Lab Commands
```bash
# Deploy lab
sudo lab/setup-bond-ovs-lab-v2.sh

# Enter lab container
sudo lab/enter-lab.sh

# Reset to clean state
sudo lab/reset-lab.sh --force

# Teardown completely
sudo lab/teardown-bond-ovs-lab.sh
```

</details>

---

## Quick Start

### Prerequisites

**Operating Systems:**
- Ubuntu 20.04+ / Debian 11+
- RHEL 8+ / Rocky Linux 8+ / AlmaLinux 8+
- Fedora (recent releases)

**Requirements:**
- Linux kernel 4.x+ with bonding module
- NetworkManager (for bond wizard)
- Open vSwitch (for OVS wizard)
- Root/sudo access
- systemd-based system

### Installation

**Quick install (recommended):**
```bash
# Clone repository
git clone https://github.com/DEC-LLC/CAAN.git
cd CAAN-System-Tools

# Run installation script
sudo ./scripts/install.sh
```

**Manual installation:**
```bash
# Install dependencies (Ubuntu/Debian)
sudo apt-get update
sudo apt-get install -y network-manager openvswitch-switch \
  ethtool dialog zenity

# Install dependencies (RHEL/Fedora)
sudo dnf install -y NetworkManager openvswitch ethtool dialog zenity

# Make scripts executable
chmod +x bonding-wizrd/*.sh
chmod +x ovs-wizrd/*.sh
```

### Basic Usage Examples

**Create an LACP bond:**
```bash
$ sudo ./bonding-wizrd/nm-bond-wizard-0.4.5.sh --apply

# Wizard displays detected interfaces:
# enp1s0 - Intel I225-V 2.5Gb/s (up, link detected)
# enp2s0 - Intel 82574L 1Gb/s (up, link detected)

# Select interfaces: enp1s0 enp2s0
# Select bond mode: 802.3ad (recommended for your hardware)
# Configure IP: DHCP or static
# Add VLANs: (optional) 100,200,300

# Review plan and confirm
# Automatic backup created → Bond configured and activated
```

**Create an OVS bridge:**
```bash
$ sudo ./ovs-wizrd/ovs-wizard-0.2.0.sh --apply

# Select operation: Create new bridge
# Bridge name: br0
# Add ports: eth2 eth3
# Configure bond: yes
# Bond mode: LACP
# Add VLANs: 10,20,30

# Review configuration → Apply changes
```

**Rollback after problem:**
```bash
# List available backups
sudo ./bonding-wizrd/nm-bond-wizard-0.4.5.sh --list-backups

# Rollback to most recent
sudo ./bonding-wizrd/nm-bond-wizard-0.4.5.sh --rollback

# Network configuration restored in seconds
```

---

## Documentation

### User Documentation

| Document | Description |
|----------|-------------|
| [**Quick Start Guide**](docs/QUICKSTART.md) | Get started in 5 minutes |
| [**User Guide**](docs/USER_GUIDE.md) | Complete usage instructions |
| [**Examples**](docs/EXAMPLES.md) | Real-world configuration examples |
| [**Troubleshooting**](docs/USER_GUIDE.md#troubleshooting) | Common issues and solutions |
| [**FAQ**](docs/FAQ.md) | Frequently asked questions |

### Technical Documentation

| Document | Description |
|----------|-------------|
| [**Architecture**](docs/ARCHITECTURE.md) | System design and components |
| [**API Reference**](docs/API_REFERENCE.md) | Library and function reference |
| [**Integration Guide**](docs/INTEGRATION.md) | Ansible, Puppet, Chef integration |
| [**Testing Guide**](docs/TESTING.md) | Lab setup and test procedures |
| [**Security**](docs/SECURITY.md) | Security architecture and audit |

### Development Documentation

| Document | Description |
|----------|-------------|
| [**Contributing Guide**](CONTRIBUTING.md) | How to contribute |
| [**Development Setup**](docs/DEVELOPMENT.md) | Developer environment setup |
| [**Code Standards**](docs/CODE_STANDARDS.md) | Coding guidelines |
| [**Roadmap**](docs/ROADMAP.md) | Future development plans |
| [**Project Structure**](docs/PROJECT_STRUCTURE.md) | Repository organization |

---

## Architecture

### High-Level System Design

```
┌─────────────────────────────────────────────────────────────────┐
│                      CAAN System Tools                           │
│                                                                  │
│  ┌───────────────┐  ┌──────────────┐  ┌────────────────────┐   │
│  │ nm-bond-wizard│  │  ovs-wizard  │  │  Web Management    │   │
│  │  (Production) │  │    (Beta)    │  │  (Development)     │   │
│  └───────┬───────┘  └──────┬───────┘  └─────────┬──────────┘   │
│          │                  │                     │              │
│  ┌───────┴──────────────────┴─────────────────────┴──────────┐  │
│  │              Shared Libraries & Services                   │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │  • validation_lib.sh - Multi-layer validation            │  │
│  │  • ui_lib.sh - CLI/GUI/TUI abstraction                   │  │
│  │  • network_lib.sh - Discovery and introspection          │  │
│  │  • backup_lib.sh - Backup and rollback framework         │  │
│  │  • logging_lib.sh - Structured logging                   │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
           ┌──────────────────┴──────────────────┐
           │                                      │
      ┌────▼─────────┐                   ┌───────▼──────┐
      │ NetworkManager│                   │ Open vSwitch │
      │   (nmcli)    │                   │ (ovs-vsctl)  │
      └────┬─────────┘                   └───────┬──────┘
           │                                      │
           └──────────────────┬──────────────────┘
                              │
                       ┌──────▼──────┐
                       │ Linux Kernel│
                       │   Network   │
                       │    Stack    │
                       └─────────────┘
```

### Technology Stack

- **Shell**: Bash 4.0+ for wizard scripts
- **Python**: Flask web backend (planned)
- **JavaScript**: Vue.js frontend (planned)
- **Testing**: Bash test framework with Podman/OVS lab
- **CI/CD**: GitHub Actions
- **Documentation**: Markdown with PDF generation

---

## Roadmap

### Current Release: v0.6.0 (February 2026)

**Status**: ✅ **Production Ready (Bond Wizard)** | 🔄 **Beta (OVS Wizard)**

**Features:**
- nm-bond-wizard v0.4.5 with security hardening
- ovs-wizard v0.2.0 with core features
- Shared validation library
- Comprehensive testing framework
- Multi-node lab environment
- CI/CD automation

### Near-Term: v1.0.0 (Target: Q2 2026)

**Focus**: OVS Wizard Feature Completion

- [ ] OVS wizard v1.0 with all core features
- [ ] Template system for common configurations
- [ ] Enhanced multi-node lab support
- [ ] Web UI alpha release
- [ ] Ansible/Puppet modules
- [ ] Container images for deployment

### Medium-Term: v1.5.0 (Target: Q3 2026)

**Focus**: Web Management & Automation

- [ ] Production-ready web UI
- [ ] REST API for automation
- [ ] Multi-node centralized management
- [ ] Configuration templates library
- [ ] Monitoring and alerting integration
- [ ] Advanced troubleshooting tools

### Long-Term: v2.0.0 (Target: Q4 2026)

**Focus**: Enterprise Features

- [ ] High-availability clustering
- [ ] Configuration drift detection
- [ ] Policy-based automation
- [ ] Integration with SDN controllers
- [ ] Compliance and audit reporting
- [ ] Professional support options

See [ROADMAP.md](docs/ROADMAP.md) for detailed development plans.

---

## Testing

### Test Infrastructure

CAAN includes comprehensive testing capabilities:

**Lab Environment:**
- Podman-based container lab with systemd
- Open vSwitch configured as LACP-capable switch
- Multiple network interfaces via veth pairs
- Fast deployment (30-60s) and reset (5s)

**Test Suite:**
- 25+ test scenarios covering all features
- Automated bond and OVS configuration tests
- IPv4/IPv6 dual-stack testing
- Failover and reliability testing
- Security and validation testing

**Coverage:**
- 100% feature coverage for bond wizard
- 85% feature coverage for OVS wizard (growing)
- Automated regression testing
- Performance benchmarking

### Running Tests

**Quick validation (2-3 minutes):**
```bash
sudo tests/validate.sh
```

**Full test suite (10-12 minutes):**
```bash
sudo tests/test-wizard.sh
```

**OVS-specific tests:**
```bash
sudo tests/test-ovs-wizard.sh
```

**Reliability testing:**
```bash
sudo tests/test-bond-reliability.sh --iterations 100
```

See [TESTING.md](docs/TESTING.md) for complete testing documentation.

---

## Contributing

We welcome contributions from the community! Whether you're fixing bugs, adding features, improving documentation, or sharing your use cases, your contributions make CAAN better for everyone.

### Ways to Contribute

- **Code**: Bug fixes, new features, optimizations
- **Documentation**: Tutorials, examples, translations
- **Testing**: Bug reports, test cases, lab scenarios
- **Community**: Answer questions, share experiences
- **Advocacy**: Blog posts, talks, case studies

### Getting Started

1. Read the [Contributing Guide](CONTRIBUTING.md)
2. Check [Good First Issues](https://github.com/DEC-LLC/CAAN/labels/good%20first%20issue)
3. Join the [Discussion Forums](https://github.com/DEC-LLC/CAAN/discussions)
4. Fork the repo and start coding!

### Development Workflow

```bash
# Fork and clone
git clone https://github.com/YOUR-USERNAME/CAAN-System-Tools.git
cd CAAN-System-Tools

# Create feature branch
git checkout -b feature/my-contribution

# Make changes and test
sudo tests/validate.sh

# Commit and push
git commit -m "feat: add new feature"
git push origin feature/my-contribution

# Create pull request on GitHub
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

---

## Community

### Communication Channels

- **GitHub Discussions**: https://github.com/DEC-LLC/CAAN/discussions
- **Issue Tracker**: https://github.com/DEC-LLC/CAAN/issues
- **Matrix Chat**: #caan-system-tools:matrix.org (planned)
- **Mailing List**: caan-users@googlegroups.com (planned)

### Getting Help

- **Documentation**: Start with [Quick Start Guide](docs/QUICKSTART.md)
- **FAQ**: Check [Frequently Asked Questions](docs/FAQ.md)
- **Discussions**: Ask questions in GitHub Discussions
- **Issues**: Report bugs via GitHub Issues

### Code of Conduct

CAAN is committed to providing a welcoming and inclusive environment. All participants are expected to adhere to our [Code of Conduct](CODE_OF_CONDUCT.md).

### Recognition

Contributors are recognized in:
- [CONTRIBUTORS.md](CONTRIBUTORS.md) - All contributors list
- Release notes for each version
- Git commit history and GitHub profiles

---

## Security

### Security Policy

CAAN takes security seriously. We follow industry best practices:

- **Input Validation**: Multi-layer validation of all inputs
- **Privilege Management**: Principle of least privilege
- **Audit Logging**: Complete audit trails
- **Secure Defaults**: Safe configurations by default
- **Regular Audits**: Ongoing security assessments

### Reporting Security Issues

**Do not report security vulnerabilities through public GitHub issues.**

Please report security vulnerabilities to:
- **Email**: security@diwanconsulting.com
- **PGP Key**: [Available on request]

Include:
- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested remediation (if any)

See [SECURITY.md](SECURITY.md) for complete security policy.

---

## License

CAAN System Tools is licensed under the Apache License 2.0.



Commercial support, training, and consulting available through:

**Diwan Enterprise Consulting LLC**
- Website: https://diwanconsulting.com
- Email: mdiwan@diwanconsulting.com
- Services: Custom development, enterprise support, training

---

## Project Statistics

| Metric | Value |
|--------|-------|
| **Lines of Code** | 25,000+ |
| **Shell Scripts** | 35+ (10,000+ lines) |
| **Python Code** | 5,000+ lines (web backend) |
| **Documentation** | 50+ files (20,000+ lines) |
| **Test Scenarios** | 25+ comprehensive tests |
| **Test Coverage** | 95%+ |
| **Supported Platforms** | 5+ Linux distributions |
| **Active Contributors** | Growing (see CONTRIBUTORS.md) |

---

## Acknowledgments

CAAN System Tools is built on the shoulders of giants:

- **NetworkManager Team** - NetworkManager is the foundation of our bond wizard
- **Open vSwitch Team** - OVS provides the SDN capabilities we build upon
- **Linux Kernel Team** - The networking stack that powers everything
- **Open Source Community** - Countless tools and libraries we depend on

Special thanks to:
- Early adopters and beta testers
- Contributors who submitted patches and improvements
- Everyone who reported bugs and provided feedback

---

## Related Projects

- **NetworkManager**: https://networkmanager.dev/
- **Open vSwitch**: https://www.openvswitch.org/
- **Podman**: https://podman.io/
- **Linux Bridge Utils**: https://wiki.linuxfoundation.org/networking/bridge

---

## About

**CAAN System Tools** is developed and maintained by **Diwan Enterprise Consulting LLC** with contributions from the open-source community.

**Mission**: Democratize advanced network configuration by providing professional-grade tools that are safe, intelligent, and accessible to everyone.

**Tagline**: OPEN IDEAS

**Founded**: 2026
**Lead Developer**: Madhav Diwan
**Organization**: Diwan Enterprise Consulting LLC
**Website**: https://diwanconsulting.com

---

<div align="center">

**CAAN System Tools** — *Professional networking tools for everyone*

*Safe • Intelligent • Open Source*

[![GitHub Stars](https://img.shields.io/github/stars/DEC-LLC/CAAN?style=social)](https://github.com/DEC-LLC/CAAN)
[![GitHub Forks](https://img.shields.io/github/forks/DEC-LLC/CAAN?style=social)](https://github.com/DEC-LLC/CAAN/fork)
[![Follow on GitHub](https://img.shields.io/github/followers/mvdiwan?style=social)](https://github.com/mvdiwan)

**Version 0.6.0** | **February 2026** | **Diwan Enterprise Consulting LLC**

[Get Started](docs/QUICKSTART.md) • [Documentation](docs/) • [Community](https://github.com/DEC-LLC/CAAN/discussions) • [Contributing](CONTRIBUTING.md)

</div>
