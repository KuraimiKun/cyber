# Evasion Analysis & Hardening

## Overview
This section focuses on understanding evasion techniques (AV bypass, AMSI bypass, Sandbox evasion) to engineer better detection and hardening strategies.

## 🎯 Target Sources: 8,000+

## 📝 Analysis Template
Use this template for documenting evasion techniques.

### [Technique Name]

- **Technique:** (e.g., Process Hollowing, API Unhooking)
- **Target:** (AV, EDR, Sandbox)
- **Mechanism:**
  Explanation of how the evasion works at a low level (e.g., modifying memory structures).

### 🛡️ Defensive Analysis

- **Detection:**
  - **ETW Providers:** (Which providers reveal this?)
  - **API Monitoring:** (Which APIs are abused?)
  - **Memory Forensics:** (Artifacts left in memory)
- **Hardening:**
  - (ASR Rules, EDR Policies, OS Configurations)

### 📚 References
- [Research Paper]
- [Blog Post]
