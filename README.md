# 🛡️ Detection Rules Library

> A curated collection of detection rules for **Wazuh** and **Sigma** format, mapped to the [MITRE ATT&CK](https://attack.mitre.org/) framework. Built from real-world threat detection experience in enterprise environments.

[![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-red?style=flat-square)](https://attack.mitre.org/)
[![Wazuh](https://img.shields.io/badge/Wazuh-Compatible-blue?style=flat-square)](https://wazuh.com/)
[![Sigma](https://img.shields.io/badge/Sigma-Rules-orange?style=flat-square)](https://github.com/SigmaHQ/sigma)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

---

## 📁 Repository Structure

```
detection-rules-library/
├── wazuh/
│   ├── credential_access/      # T1003, T1110
│   ├── execution/              # T1059
│   ├── lateral_movement/       # T1021
│   ├── command_and_control/    # T1071, T1105
│   ├── defense_evasion/        # T1562, T1055
│   └── impact/                 # T1486
├── sigma/
│   ├── windows/                # Windows-specific Sigma rules
│   └── linux/                  # Linux-specific Sigma rules
└── docs/
    └── MITRE_MAPPING.md        # Full ATT&CK technique mapping
```

---

## 🗺️ ATT&CK Coverage

| Tactic              | Technique | ID     | Rule Format     | Severity |
|---------------------|-----------|--------|-----------------|----------|
| Credential Access   | Brute Force | T1110 | Wazuh + Sigma  | 🔴 High  |
| Credential Access   | OS Credential Dumping | T1003 | Wazuh + Sigma | 🔴 Critical |
| Execution           | Command & Scripting Interpreter | T1059 | Wazuh + Sigma | 🟠 High |
| Lateral Movement    | Remote Services | T1021 | Wazuh | 🟠 High |
| C2                  | Application Layer Protocol | T1071 | Wazuh + Sigma | 🟠 High |
| C2                  | Ingress Tool Transfer | T1105 | Sigma | 🟠 Medium |
| Defense Evasion     | Impair Defenses | T1562 | Wazuh + Sigma | 🔴 High |
| Defense Evasion     | Process Injection | T1055 | Sigma | 🔴 High |
| Impact              | Data Encrypted for Impact | T1486 | Wazuh + Sigma | 🔴 Critical |

---

## 🚀 Quick Start

### Wazuh

1. Copy the rule file to your Wazuh manager:
```bash
cp wazuh/credential_access/T1110_brute_force.xml /var/ossec/etc/rules/local_rules.xml
```

2. Restart Wazuh manager:
```bash
systemctl restart wazuh-manager
```

3. Verify rules loaded:
```bash
/var/ossec/bin/ossec-logtest
```

### Sigma

Convert to your target SIEM using `sigmac` or `pySigma`:

```bash
# Convert to Splunk SPL
sigma convert -t splunk sigma/windows/T1003_lsass_dump.yml

# Convert to Elastic ESQL
sigma convert -t elasticsearch sigma/windows/T1055_process_injection.yml

# Convert to Wazuh
sigma convert -t wazuh sigma/windows/T1562_defense_evasion.yml
```

---

## 📋 Rule Quality Standards

Each rule in this library follows these standards:

- ✅ Mapped to specific MITRE ATT&CK technique(s)
- ✅ Tested against real attack simulations (Atomic Red Team / Caldera)
- ✅ Documented false positive scenarios
- ✅ Tuned to minimize alert fatigue
- ✅ Includes severity level and response guidance

---

## 🧪 Testing Rules

Rules were validated using:
- **[Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)** — automated attack simulation
- **[Caldera](https://github.com/mitre/caldera)** — adversary emulation
- **Purple team exercises** — manual validation in lab environment

---

## 📖 Documentation

- [MITRE ATT&CK Mapping](docs/MITRE_MAPPING.md)
- [Contributing Guidelines](CONTRIBUTING.md)
- [False Positive Handling](docs/FALSE_POSITIVES.md)

---

## 👤 Author

**Bui Thanh Toan** — Security Engineer
Cyber Security Engineer with experience in SIEM operations, detection engineering, and threat hunting across enterprise environments.

- 📧 btoan123123@gmail.com
- 🌐 [buithanhtoan.vercel.app](https://buithanhtoan.vercel.app)

---

## ⚠️ Disclaimer

These rules are provided for **defensive purposes only**. Always test in a non-production environment before deploying. Tune thresholds and conditions to fit your specific environment to avoid false positives.

---

## 📄 License

MIT License — free to use, modify, and distribute with attribution.
