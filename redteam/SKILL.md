---
name: redteam
description: Perform a "red team" security and risk assessment of the codebase. Use when user says "/redteam", "red team this code", or asks for a security/vulnerability audit.
---

# Redteam Skill

## Overview
This skill implements a comprehensive red teaming methodology to identify weaknesses, blind spots, and potential improvements in a codebase. It investigative failures from multiple angles including security, architecture, and logic.

## Workflow
1.  **Analyze**: Audit the codebase using the specialized lenses defined in [criteria.md](references/criteria.md).
2.  **Report**: Save all findings to `RedTeamFindings.md` in the workspace root.
3.  **Default Output Format**:
    *   `* [Module/File] [Vulnerability Name or CVE] - [One-line description]`
4.  **Verbose Output Format**:
    *   Triggered by "verbose", "detailed", or "/redteam --verbose".
    *   Include sub-bullets for each finding:
        *   `  - Finding: [Detailed explanation of the technical root cause]`
        *   `  - Exploit: [Step-by-step description of how an attacker would leverage this]`
        *   `  - Resolution: [Actionable code changes or configuration fixes to mitigate]`

## Usage Examples
- `/redteam`: Run standard audit.
- `/redteam verbose`: Run audit with detailed exploit and resolution notes.
- "red team the auth module": Perform a targeted audit on a specific component.

## Methodology
The skill uses 10+ investigative angles including:
- **Premortem Analysis**: Why would this fail in 6 months?
- **Security Audit**: Auth bypass and privilege escalation.
- **Architecture Stress**: 100x load failure points.
- **Supply Chain**: Dependency vulnerabilities.
- **Abuse Scenarios**: Weaponization for spam/DDoS.
