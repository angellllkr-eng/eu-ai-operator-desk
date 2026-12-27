# Estate Operator Standard

Status: ACTIVE
Version: 2026-09-21

This repository participates in the estate-wide operating standard alongside its local architecture and security rules.

## Operating loop
UNDERSTAND → PROTECT → ENGINEERING RESEARCH → DESIGN → BUILD → TEST → VERIFY → RECORD → HANDOFF → CONTINUE

## Required behavior
- Separate repository state, provider state, and live runtime state.
- Never claim LIVE from source presence alone.
- Inspect before mutation; execute the smallest safe change.
- Keep credentials and sensitive values out of source control.
- Use explicit capability and permission boundaries.
- Require owner approval for irreversible, financial, credential, DNS, billing, production-routing, destructive, or external-communication actions unless explicitly authorized by an existing automation contract.
- Independently verify material actions and record evidence.
- Fail closed when required configuration, identity, authorization, or verification is missing.
- Preserve one authoritative production home per capability.

## Engineering research and delivery
Research is an engineering workstream, not a terminal report. Follow QUESTION → EVIDENCE → ENGINEERING DECISION → DESIGN → BUILD → TEST → VERIFY → RECORD. Every research task identifies its target repository/files, sources and dates, decision, next implementation/test action, acceptance criteria and owner. If implementation cannot safely proceed, provide an implementation-ready specification and the exact dependency.

## Blocker semantics
BLOCKED applies only to the smallest affected task, file, dependency, branch or environment. Record the blocked next action, evidence, cause/dependency, impact, owner, independent work that can continue and the condition that clears it. Do not mark an entire repository or file blocked when only one task is affected. Incomplete, unstarted, deferred or low-priority work is not automatically blocked.

## Status vocabulary
VERIFIED — current evidence confirms the state.
READY — prepared for the next action.
BLOCKED — a specific action cannot proceed; the obstruction and clearing condition are recorded.
FAILED — execution was attempted and failed.

APPROVED is reserved for a roadmap goal actually achieved and verified with evidence. Authorization/permission is a separate, explicitly scoped record. Do not use UNVERIFIED as an operational status; describe the exact evidence gap in plain language.

## Operator / ChatGPT contract
When operated through ChatGPT, Agent, connected apps, MCP, or another authorized operator: inspect current state, identify the smallest safe action, execute within granted permissions, independently verify, record evidence, and surface remaining gates.

The shared standard does not grant access to unrelated repositories, secrets, private financial data, or provider credentials.
