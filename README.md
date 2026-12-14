# 🛡️ Splunk SIEM Threat Detection & Home Lab

Hands-on **Splunk Enterprise SIEM** home lab built on **Oracle VirtualBox** using Ubuntu Linux virtual machines to simulate real-world SOC workflows—covering log ingestion, `systemd` service management, disk space troubleshooting, failed SSH authentication detection, and threat reporting.

## 📄 Lab Report
- **Complete Lab Report (PDF):** [`Splunk_SIEM_Lab_Report_Vedant_Rajput.pdf`](./Splunk_SIEM_Lab_Report_Vedant_Rajput.pdf)

## 🏗️ Architecture & Lab Setup
| Component | Role | Details |
| :--- | :--- | :--- |
| 🖥️ **Hypervisor** | Virtualization Layer | Oracle VirtualBox |
| 🛡️ **Splunk Server VM** | SIEM & Log Search | Ubuntu Linux running `Splunkd.service` (`systemd`) |
| 🎯 **Log Source VM** | Target / Endpoint | Ubuntu Linux (`victim-ubuntu`) generating auth & system logs |
| 🌐 **Network Access** | Splunk Web UI | VirtualBox TCP port forwarding (`127.0.0.1:8000` -> `10.0.2.15:8000`) |

## 🔍 Key Steps & Troubleshooting Covered
1. **⚙️ Splunk Installation & Service Setup:** Installed the Splunk Enterprise `.deb` package, verified active process/service state, and enabled `systemd` boot-start (`Splunkd`).
2. **💾 Disk Space & Stability Troubleshooting:** Diagnosed disk pressure / full-disk errors (`No space left on device`), checked directory size usage, reclaimed space by removing unused components (such as `splunk-visual-exporter`), and restarted `Splunkd` cleanly.
3. **🚨 Log Ingestion & Threat Detection:** Searched indexed logs in `lab_logs` for failed SSH login attempts (`failed password`), analyzed source, host, sourcetype, and timestamp patterns, and saved a **Failed SSH Login Detection** report.

## 💻 Sample SPL Query
```spl
index="lab_logs" "failed password"
| stats count by _time host source sourcetype _raw
