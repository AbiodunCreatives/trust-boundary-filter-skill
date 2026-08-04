# Trust Boundary Filter Skill

A high-signal agent skill for evaluating smart-contract and DeFi bug reports using the **trust boundary principle**.

Most new bug hunters submit findings that only an admin, owner, or multisig can trigger. This skill teaches agents (and humans) to filter those out immediately so only real, attacker-exploitable vulnerabilities are accepted.

## Core Philosophy

> “Can a random wallet, with zero special permissions, walk in and trigger this end to end?  
> If yes → finding.  
> If it needs an admin key first → design note, not a bug.

## What This Skill Does

- Quickly rejects reports that rely on privileged roles (owner, admin, multisig, deployer, etc.)
- Accepts only findings that an untrusted user can fully execute
- Correctly handles the important exception cases (broken multisigs, bypassable timelocks, missing access control on admin functions, privilege escalation, etc.)
- Provides clear verdict templates and a hunter checklist
- Dramatically reduces wasted bug bounty submissions and false positives

## Installation / Usage

### Option 1 – Clone the repository

git clone https://github.com/AbiodunCreatives/trust-boundary-filter-skill.git

Then point your agent to the skill.md file.

Option 2 – Use the raw file directly

https://raw.githubusercontent.com/AbiodunCreatives/trust-boundary-filter-skill/main/skill.md

Option 3 – Copy the skill 

Simply copy the contents of skill.md into your agent’s skills directory or system prompt.File Structure

├── README.md          ← You are here
└── skill.md           ← The actual skill definition

When to Use This Skill

Bug bounty triage
Internal security reviews
Automated vulnerability scanning prioritization
Mentoring new smart-contract security researchers
Any workflow where distinguishing “admin can do X” from “attacker can do X” matters

Original InsightThis skill is based on practical lessons shared by @dontfadedave in this thread:
https://x.com/dontfadedave/status/2084693001939440073

LicenseMIT – free to use, modify, and distribute.


