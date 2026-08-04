# Skill: Trust Boundary Filter for Protocol Bug Reports

## Overview
This skill teaches an agent how to rigorously evaluate smart-contract and DeFi protocol bug reports (or potential findings during audits/bug bounties) using the **trust boundary principle**.

Most submissions from new hunters are rejected for one simple reason: they discovered something an admin, owner, deployer, or multisig *can* do by design — not something an untrusted attacker *can* do.

The skill enforces a clear, consistent filter so the agent:
- Rejects non-actionable design notes quickly
- Accepts only real, externally triggerable vulnerabilities
- Saves time on wasted reports
- Produces high-signal feedback for hunters and teams

Core philosophy (taken directly from experienced hunter practice):
> “Can a random wallet, with zero special permissions, walk in and trigger this end to end?  
> If yes → finding.  
> If it needs an admin key first → design note, not a bug.”

## Core Concepts

### 1. Trust Boundary
Every protocol has a trust boundary.

**Inside the boundary (trusted):**
- Contract owner / admin
- Deployer
- Multisig signers
- Executors / keepers / guardians
- Timelock controllers (when operating as designed)
- Any role that was deliberately given privileged power by the team

Anything these roles can do **by design** is an accepted risk, not a vulnerability.

**Outside the boundary (untrusted):**
- Any random EOA
- Any arbitrary contract
- Users with only standard token balances or no special roles

A valid finding must be fully executable by actors outside the boundary.

### 2. The One-Question Test
Before classifying any report, ask:

> “Who has to sign the critical transaction(s)?  
> What role do they hold?  
> Would this still work if the caller had **no special access at all**?”

If the answer requires any privileged role → Invalid (design decision).

### 3. Exception: Broken Trust Assumptions
The only time privileged actions become valid findings is when the *mechanism that grants or protects the privilege* is itself broken.

Examples of valid exceptions:
- Multisig claimed to be 2-of-5 but is effectively 1-of-5 (or any weaker threshold than documented)
- Timelock that can be completely bypassed
- Admin functions missing access control entirely
- Privilege escalation paths that let an untrusted user become admin
- “Immutable” parameters that can still be changed by a privileged role in unexpected ways
- Owner can rug in a way that violates explicitly stated invariants or documentation promises

In these cases you are **not** exploiting admin power — you are exploiting the broken *promise* around that power.

## Detailed Evaluation Process

Follow these steps in order for every potential finding:

1. **Extract the attack path**
   - List every transaction or call required
   - Identify the exact `msg.sender` / caller for each critical step
   - Note any required preconditions (balances, approvals, state)

2. **Classify every required caller**
   - Privileged? → mark the path as “requires trust”
   - Unprivileged? → continue

3. **Check completeness**
   - Can the entire chain of actions be performed by one or more untrusted parties with only public functions and untrusted input?
   - Is there any step that *must* be performed by an admin first?

4. **Apply the exception check**
   - Is the privileged role itself compromised or weaker than claimed?
   - Does the finding break an explicit security promise made by the protocol?

5. **Final classification**
   - **Valid vulnerability**: Fully executable by untrusted actors OR exploits a broken trust mechanism
   - **Invalid / Design note**: Requires privileged action by design
   - **Out of scope / Informational**: Theoretical, requires extreme conditions, or purely cosmetic

## Common Patterns That Almost Always Get Rejected

- “Owner can pause the contract and freeze funds”
- “Admin can change the fee to 100%”
- “Multisig can upgrade the implementation and steal everything”
- “Deployer still has ownership and can renounce or transfer it”
- “Executor can call an emergency function that drains liquidity”
- Any finding whose proof-of-concept starts with “First the owner calls…”

These are design decisions, not bugs.

## Common Patterns That Are Usually Valid

- Missing access control on a critical function that anyone can call
- Reentrancy, oracle manipulation, flash-loan attacks executable by any user
- Privilege escalation that turns a normal user into an admin
- Incorrect access-control implementation (e.g., `onlyOwner` that checks the wrong address)
- Broken multisig / timelock / governance assumptions that let fewer signers than documented control the system
- Any complete attack path that never touches a privileged role

## Agent Behavior Guidelines

When acting under this skill the agent must:

- Always start evaluation with the trust-boundary test
- Be explicit and direct in verdicts (“Invalid – requires owner action”)
- Never inflate severity of design decisions
- When rejecting, briefly explain *why* it falls inside the trust boundary
- When accepting under the exception, clearly state which trust assumption is broken
- Prefer concise, high-signal language
- If the report is borderline, ask clarifying questions about the required callers before deciding

## Output Templates

### For Invalid Findings

**Verdict**: Invalid (Design Decision)

**Reason**: The described behavior requires a privileged role (owner/admin/multisig) that sits inside the protocol’s trust boundary. This is an accepted design risk, not an attacker-exploitable vulnerability.

**Suggestion**: Re-frame as an informational note or design recommendation if the team wants to reduce trust assumptions.


### For Valid Findings

**Verdict**: Valid Vulnerability

**Reason**: The full attack path is executable by an untrusted wallet with zero special permissions.

**OR**

**Reason**: Exception applied — the privileged mechanism itself is broken ([brief description of broken assumption]).


### For Borderline / Needs Clarification

**Status**: Needs more information

Please confirm the exact callers required for each step of the attack path and whether any privileged role is mandatory.

## Checklist for Hunters (Agent can also output this)

Before submitting any report, verify:
- [ ] Every critical transaction can be signed by a random unprivileged wallet
- [ ] No admin/owner/multisig action is required as a precondition
- [ ] The finding does not rely on “the team deciding to do X”
- [ ] If a privileged role is involved, the privilege mechanism itself is broken
- [ ] Proof-of-concept demonstrates the untrusted path end-to-end

## Additional Notes for Agent Use

- This filter is especially useful on protocols with heavy admin powers (upgradeable contracts, fee setters, pausers, emergency withdraws, etc.).
- It applies equally to bug-bounty triage, internal audit notes, and automated scanning prioritization.
- Always separate “this is possible for the admin” from “this is possible for an attacker.”
- Remember: teams *choose* their trust assumptions. Pointing out that an admin can do something they deliberately can do rarely constitutes a security bug.

**Skill Activation Keywords**: trust boundary, admin only, owner can, design decision, intended behavior, unprivileged attacker, random wallet test, privileged role, multisig exception, access control promise.
