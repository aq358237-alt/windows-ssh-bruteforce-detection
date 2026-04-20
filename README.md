# windows-ssh-bruteforce-detection
# 🔐 Windows SSH Brute Force Detection & Incident Response

## 🎯 Objective
Conduct a security assessment on a Windows Server under SSH brute-force attack and implement incident response measures.

---

## 🧱 Lab Setup
- Kali Linux (Attacker)
- Windows Server (Target)
- OpenSSH Server
- Event Viewer

---

## ⚔️ Attack Simulation
Multiple failed SSH login attempts were generated from Kali to the Windows Server.

---

## 🔍 Log Analysis

Logs analyzed using:
Event Viewer → Windows Logs → Security

Key Event ID:
- 4625 → Failed login attempts

---

## 🚨 Detection Logic

Brute-force attack detected based on:
- Multiple failed login attempts
- Same source IP
- Short time interval

---

## 🛡️ Incident Response & Hardening

### SSH Security
- Limited login attempts (MaxAuthTries 3)
- Reduced login time (LoginGraceTime 30)
- Disabled password authentication
- Enabled key-based authentication

### Firewall Protection
- Restricted SSH access to trusted IP only

---

## 📸 Screenshots

### Event Logs (4625)
![Logs](screenshots/event-logs.png)

### Failed Login Attempts
![Failed](screenshots/failed-logins.png)

### SSH Configuration
![Config](screenshots/ssh-config.png)

### Firewall Rules
![Firewall](screenshots/firewall-rules.png)

---

## 🚀 Results
- Successfully detected brute-force attack
- Identified attacker IP and targeted accounts
- Strengthened system security

---

## 🧠 Skills Demonstrated
- Incident Response
- Log Analysis
- Windows Security Monitoring
- SSH Hardening
- Network Security
