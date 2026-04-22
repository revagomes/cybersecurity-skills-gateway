# Cybersecurity Skills Gateway

A lightweight gateway skill that gives any AI agent on-demand access to **754 production-grade cybersecurity skills** from the [Anthropic Cybersecurity Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) library — without cloning the full repo.

## How it works

Instead of downloading all 754 skills locally, the agent fetches the index on demand and loads only the skill it needs via raw GitHub URLs. Each skill costs ~30 tokens to scan (frontmatter) and 500–2,000 tokens to fully load.

## Compatible platforms

| Platform | Integration file |
|----------|-----------------|
| [Kiro](https://kiro.dev) | `.kiro/skills/cybersecurity-skills-gateway/SKILL.md` |
| [Claude Code](https://claude.ai/code) | `.claude-plugin/plugin.json` + `CLAUDE.md` |
| Any [agentskills.io](https://agentskills.io)-compatible agent | `SKILL.md` (root) |
| Cursor, Copilot, Gemini CLI, Codex CLI, etc. | `SKILL.md` or `CLAUDE.md` |

## Installation

**Kiro / agentskills.io:**
```bash
npx skills add revagomes/cybersecurity-skills-gateway
```

**Manual (any platform):**
Copy the relevant file for your platform into your project.

## Coverage

754 skills · 26 domains · 5 framework mappings (MITRE ATT&CK, NIST CSF 2.0, MITRE ATLAS, D3FEND, NIST AI RMF)

| Domain | Skills |
|--------|--------|
| Cloud Security | 60 |
| Threat Hunting | 55 |
| Threat Intelligence | 50 |
| Web Application Security | 42 |
| Network Security | 40 |
| Malware Analysis | 39 |
| Digital Forensics | 37 |
| Security Operations | 36 |
| Identity & Access Management | 35 |
| SOC Operations | 33 |
| Container Security | 30 |
| OT/ICS Security | 28 |
| API Security | 28 |
| Vulnerability Management | 25 |
| Incident Response | 25 |
| Red Teaming | 24 |
| Penetration Testing | 23 |
| Endpoint Security | 17 |
| DevSecOps | 17 |
| Phishing Defense | 16 |
| Cryptography | 14 |
| Zero Trust Architecture | 13 |
| Mobile Security | 12 |
| Ransomware Defense | 7 |
| Compliance & Governance | 5 |
| Deception Technology | 2 |

## License

Apache-2.0
