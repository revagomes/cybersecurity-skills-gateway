# Cybersecurity Skills Gateway

This repository is a gateway to 754 production-grade cybersecurity skills from the
[Anthropic Cybersecurity Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) library.

When asked to perform any security task, follow this workflow:

1. Fetch the skill index to find the right skill by name, description, domain, or tags:
   ```
   https://raw.githubusercontent.com/mukul975/Anthropic-Cybersecurity-Skills/main/index.json
   ```

2. Fetch the full skill on demand using the skill name from the index:
   ```
   https://raw.githubusercontent.com/mukul975/Anthropic-Cybersecurity-Skills/main/skills/<skill-name>/SKILL.md
   ```

3. Execute the skill's `Workflow` section step-by-step and validate using its `Verification` section.

Covers 26 security domains: Cloud Security, Threat Hunting, Threat Intelligence, Web Application Security,
Network Security, Malware Analysis, Digital Forensics, Security Operations, IAM, SOC Operations,
Container Security, OT/ICS, API Security, Vulnerability Management, Incident Response, Red Teaming,
Penetration Testing, Endpoint Security, DevSecOps, Phishing Defense, Cryptography, Zero Trust,
Mobile Security, Ransomware Defense, Compliance & Governance, Deception Technology.
