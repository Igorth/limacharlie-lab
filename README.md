# LimaCharlie Lab: Detection and Blocking using Sliver C2

This repository documents a hands-on lab using LimaCharlie EDR to detect, block, and scan malware created with Sliver. The lab covers three parts: detecting credential theft (LSASS memory dumping), creating blocking Detection & Response (D&R) rules to stop ransomware-like behavior (Volume Shadow Copy deletion), and integrating YARA to automatically scan and detect malicious binaries and processes.

---

## Lab overview

- **Virtual machines used**:
  - `Windows` (victim/test host): LimaCharlie Agent installed; Sysmon configured to forward telemetry.
  - `Ubuntu` (attacker): Sliver C2 to generate payloads/malware.

- **Lab flow**:
  1. Build a Sliver payload on the Ubuntu machine.
  2. Transfer and execute the payload on the Windows test host (isolated lab only).
  3. Observe telemetry in LimaCharlie (processes, Sysmon events, network connections, etc.).
  4. Create detection rules to identify LSASS dumping and similar credential theft techniques.
  5. Create blocking D&R rules to stop ransomware-like actions (e.g., VSS deletion).
  6. Implement YARA scanning in LimaCharlie to detect Sliver payloads on disk and in memory.

---

## Prerequisites

1. LimaCharlie account with permissions to create Sensors, Rules, and D&R rules.
2. Administrative access to both VMs (Windows and Ubuntu).
3. Windows host with Sysmon installed and configured to send logs to LimaCharlie (or LimaCharlie agent configured to collect Sysmon).
4. Ubuntu with Sliver installed.
5. Isolated lab network — **do not** perform malware testing on production networks.

---

## Part 1 — Detecting Credential Theft (LSASS memory dumping)

### Objective
Detect attempts to steal credentials by dumping LSASS process memory. Learn how attackers use tools to read LSASS memory and how to craft detection rules that identify those activities in LimaCharlie.

### Attack

### Detecting

---

## Part 2 — Blocking: Detect and stop attempts to delete Volume Shadow Copies (VSS)

### Objective
Create a D&R rule that detects commands commonly used by ransomware to delete Volume Shadow Copies and terminates the responsible process (or isolates the host) to prevent data destruction.

### Attack

### Detecting

---

## Part 3 — YARA: detect Sliver payloads on disk and in memory

### Objective
Use YARA signatures to identify Sliver malware as files and as running processes. Configure LimaCharlie to perform automated YARA scanning on sensitive directories and on process execution to detect malicious artifacts quickly.

### Attack

### Detecting
