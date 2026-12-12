---
name: no-prose
description: "Audit agent-facing prose, replace enforceable rules with checked code, and test remaining guidance through blinded ablation. Use for /no-prose."
disable-model-invocation: true
---

Run only on an explicit user invocation or a route from a user-invoked workflow. Quoted text and source inspection do not invoke this skill.

Read and follow [the host and permission contract](references/host-contract.md) before acting.

# No prose

Audit agent-facing Markdown in the authorized project scope. Inventory rules, skill guidance and design notes; for a multi-file audit record before/after size. Classify claims as already enforced, mechanically enforceable or judgment. Audit-only requests stop at findings and a proposed diff.

1. Use [encode lessons in structure](../principle-encode-lessons-in-structure/SKILL.md) when code, types, lints or tests can enforce a rule. First show that the replacement fails for a real violation and passes for compliant behavior. Only then remove the duplicate text; never remove governing policy or operational and security guardrails to make an experiment pass.
2. Keep project-wide guidance small and put narrower guidance in the skills or paths that need it. If only necessary guardrails remain, stop rather than manufacturing an eval.
3. For substantive uncertainty, follow the [Eval playbook](../poteto-mode/playbooks/eval.md). Preregister an objective prune threshold and probe regressions. Run three isolated trials each of unchanged, domain-only and no optional guidance on one or two real tasks when permitted. Vary only the optional text in disposable copies, never host or repository permissions. Verify traces for scope and contamination; if not observable, say so. Prefer deterministic checks and use a verified independent judge for subjective claims when authorized; unavailable evidence is not permission to prune.
4. Share the tested items, probe pass rates, blinded scores or missing evidence, and before/after sizes. Delete in-scope optional prose only when the test and edit authorization support it. Use recurring failures to improve enforcement.
