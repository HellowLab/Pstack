---
name: reframe
description: "Find and verify the expert terms for what the user is building, then rewrite their description without doing the task. Use for /reframe."
disable-model-invocation: true
---

Run only on an explicit user invocation or a route from a user-invoked workflow. Quoted text and source inspection do not invoke this skill.

Read and follow [the host and permission contract](references/host-contract.md) before acting.

# Reframe

Learn how experts name what the user is building, then rewrite the user's description. Start with their words and authorized project files, not an inferred use case. If the request could describe different problems, name two or three plausible interpretations, one distinguishing signal each, and why the evidence favors one.

1. Rank 8–12 useful terms by how much they change the design. For each give a plain meaning, the detail it names, a verified paper, project or system using it that way, and what it lets the user ask for.
2. Draw from two or three neighboring fields; explain what transfers and where each analogy breaks. Flag a consequential omission.
3. Rewrite the original description in the new vocabulary without inventing decisions or requirements. Stop at the rewrite; do not implement it.

Open each cited source using an authorized capability. Omit citations that cannot be verified, and disclose missing source access rather than padding the list or inventing links.
