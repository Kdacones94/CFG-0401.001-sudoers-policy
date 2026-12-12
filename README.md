category: Users, Groups & Auth
script number: CFG-0401.001

# CFG-0401.001: sudoers-policy

## Project Summary
Validates and deploys a scoped /etc/sudoers.d drop-in and audits broad NOPASSWD rules. Distributed as a named Git submodule (`submodules/CFG-0401.001-sudoers-policy`) within [`Kdacones94/Debian-Systemd-Example-Services`](https://github.com/Kdacones94/Debian-Systemd-Example-Services.git) for Debian 13 (Trixie).

## Package Dependencies
Required Debian packages for this submodule and runtime service:

| Package | Role & Purpose |
| :--- | :--- |
| `sudo` | Required runtime/tooling package for `CFG-0401.001` |
| `coreutils` | Required runtime/tooling package for `CFG-0401.001` |
| `systemd` | Required runtime/tooling package for `CFG-0401.001` |

## Directory Structure
```text
submodules/CFG-0401.001-sudoers-policy/
├── bin/
│   └── CFG-0401.001-sudoers-policy.sh          # Main idempotent administration script
├── systemd/
│   ├── CFG-0401.001-sudoers-policy.service     # Hardened oneshot systemd service unit
│   └── CFG-0401.001-sudoers-policy.timer       # Recurring systemd timer unit
├── metadata/
│   ├── manifest.json             # Submodule metadata and dependencies
│   └── MANIFEST.sha256           # SHA-256 checksums of repository files
├── .env.example                  # Default environment variable template
├── .gitignore                    # Git ignore patterns
├── CHANGELOG.md                  # Release changelog
├── LICENSE                       # MIT License
└── README.md                     # Submodule documentation
```

## File Descriptions & Target Locations
| Repository File | Installed Path on Debian | Purpose |
| :--- | :--- | :--- |
| `bin/CFG-0401.001-sudoers-policy.sh` | `/usr/local/sbin/CFG-0401.001-sudoers-policy.sh` | Idempotent Bash script (`0750`). |
| `systemd/CFG-0401.001-sudoers-policy.service` | `/etc/systemd/system/CFG-0401.001-sudoers-policy.service` | Hardened `oneshot` service (`0644`). |
| `systemd/CFG-0401.001-sudoers-policy.timer` | `/etc/systemd/system/CFG-0401.001-sudoers-policy.timer` | Recurring `systemd` timer (`daily`, `0644`). |
| `.env.example` | `/etc/default/CFG-0401.001-sudoers-policy` | Configuration overrides (`0640`). |

## Setup Instructions
```bash
git submodule add https://github.com/Kdacones94/CFG-0401.001-sudoers-policy.git submodules/CFG-0401.001-sudoers-policy
sudo install -m 0750 bin/CFG-0401.001-sudoers-policy.sh /usr/local/sbin/
sudo install -m 0640 .env.example /etc/default/CFG-0401.001-sudoers-policy
sudo install -m 0644 systemd/CFG-0401.001-sudoers-policy.* /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now CFG-0401.001-sudoers-policy.timer
```
