---
name: poteto-help
description: "Guide users through Pstack setup, skills, playbooks, and limitations. Use for /poteto-help or Pstack help."
disable-model-invocation: true
---

Run only on an explicit user invocation or a route from a user-invoked workflow. Quoted text and source inspection do not invoke this skill.

Read and follow [the host and permission contract](references/host-contract.md) before acting.

# Poteto help

Answer the user's question about pstack, hand them a prompt they can send, and link the file the answer came from. For a help question, don't start the work. The user asked how, and a pstack run spends real tokens, so let them send the prompt.

A message that asks for work, such as "use pstack to fix this bug", is not a help question. Read [`poteto-mode`](../poteto-mode/SKILL.md), do the work under it, and explain that persistence depends on the actual host.

This file maps questions to the skills and guide pages that hold the answers. Those files own the details. Read the file you route to before you quote it, and trust it when it disagrees with this map. The links here point into the installed plugin, which the user may not be able to open, so give the user the file's public copy: `https://github.com/HellowLab/Pstack/blob/main/` followed by its path.

## Find out what they need

Infer the need from the message and the conversation. A named situation, such as "which skill reviews a PR?", goes straight to its section. If the need is still unclear, ask one multiple-choice question with these options. Bundle it with the setup offer below when both are needed, then answer the section they pick:

- Get set up
- Start a task with `/poteto-mode`
- Pick a skill for a situation
- Fix a run that went wrong
- Make pstack my own

Check the state that changes the answer, and mention it only when it does:

- Reuse confirmed role preferences from the current conversation or an explicitly identified, authorized project document. Do not search unrelated global configuration or infer that setup never ran because no preferences are available here.
- No `verify-*` skill or other app harness in the project means agents have no scripted way to drive the app. Mention `/create-verification-skill` when the question is about proving a change works.

When the question concerns races, invariants, or cases ordinary tests rarely reach, inspect discoverable project-local formal verification skills and verifier harnesses. If none is available, mention `/create-formal-verification-skill`; absence of a skill does not prove no formal checks exist. If covered code changed since the recorded sync commit, including uncommitted changes, mention `/maintain-formal-verification-skill`.

When no role preferences are available and they affect the answer, offer setup at most once per chat. It matters when the user is new, asks about setup or cost, or needs to know which models run. Ask whether they want to choose role models and a reasoning budget now. Offer these choices:

- Now. After acceptance, route to [`setup-pstack`](../setup-pstack/SKILL.md) and answer the original question too.
- Later. Answer the original question and say that Pstack works without setup: unconfigured workers use the newest verifiably compatible model, with inherited host settings as the fallback.

Continue answering the original question while the offer is pending. Reuse confirmed preferences without repeating setup. The offer does not authorize changing models, writing preferences, or changing host settings.

## Get set up

1. Install Pstack only through a supported host plugin installation surface. This is an independent adaptation, not the official Cursor release. Native compatibility must be verified; no marketplace listing is published by these instructions.
2. Optionally run [`/setup-pstack`](../setup-pstack/SKILL.md) to choose a reasoning budget and model preferences for each role using the host's available controls. Review and accept the proposed settings before saving them. Without setup, use the host contract’s latest-compatible defaults; saved preferences apply in future sessions only when the host's loading mechanism has been verified.
3. Start a real task with `/poteto-mode`, a goal, and a check that can pass or fail.

Setup offers once each to generate an app verification skill and a formal verification skill when the project lacks a suitable workflow. Generation requires acceptance; a declined offer is not repeated.

Installing does not authorize an external action. Explicit-only skills run on invocation or a route from an invoked workflow; setup retains upstream's automatic eligibility. Read [`references/prompting.md`](references/prompting.md) to word the first prompt. Extra candidates and independent reviewers consume time and tokens; use only actual available workers and resolve model settings under the host contract. Missing independent review remains a gap.

## Start a task with `/poteto-mode`

`/poteto-mode` matches the task to a playbook, copies the playbook's steps into the todo list, and runs the other skills as the steps need them. A step it skips stays in the list as `skip: <reason>`. A good prompt states the goal and how to tell it's done. It doesn't list skills, because a hand-written sequence tends to drop or reorder steps the playbook would keep. Read [`references/prompting.md`](references/prompting.md) before you help word one. [Guide page 2](https://github.com/cursor/plugins/blob/df581122cde17e6e27686b5a448bde23e4ad4318/pstack/docs/guide/02-poteto-mode.md) has examples.

Native mode UI and persistent activation are not assumed. Invoke the skill for a new task, honor opt-out, and match a new playbook when the user changes tasks. There is no registered poteto-agent type; use only actual permitted host delegation.

## Pick a skill

The default answer is `/poteto-mode`, which runs most of the others when its steps need them. Name a skill directly when the user wants more or less of something than the playbook gives. Read the skill before you recommend it, and give one example prompt.

| The user wants to | Skill |
|---|---|
| Do any non-trivial task with rigor | [`/poteto-mode`](../poteto-mode/SKILL.md) |
| Check that the agent understood the goal before work begins | [`/in-your-own-words`](../in-your-own-words/SKILL.md) |
| Rewrite a prompt with an expert approach, primary sources, specific methods, and an outside check; return the prompt without executing the task | [`/sharpen`](../sharpen/SKILL.md) |
| Catch up on changes in this chat, with every pending decision explained | [`/ketchup`](../ketchup/SKILL.md) |
| Find sourced expert vocabulary and rewrite a description | [`/reframe`](../reframe/SKILL.md) |
| Know how code works now, or where new code should live | [`/how`](../how/SKILL.md) |
| Know why code is shaped this way, or where a number came from | [`/why`](../why/SKILL.md) |
| Understand a change or subsystem, explained plainly | [`/teach`](../teach/SKILL.md) |
| Catch up on their own recent work on a topic | [`/recall`](../recall/SKILL.md) |
| Know what a small diff could break outside itself | [`/blast-radius`](../blast-radius/SKILL.md) |
| Settle types and module shape before code that crosses a function boundary | [`/architect`](../architect/SKILL.md) |
| Get several attempts at one brief, merged into the best one | [`/arena`](../arena/SKILL.md) |
| Run parallel checks over slices, or race workers, through actual supported workers | [`/swarm`](../swarm/SKILL.md) |
| Have actual reviewers run safe reproductions and retain rerun-verified failures | [`/interrogate`](../interrogate/SKILL.md) |
| Fix a bug test-first when a cheap local test exists | [`/tdd`](../tdd/SKILL.md) |
| Apply TypeScript rules to `.ts` or `.tsx` work | [`/typescript-best-practices`](../typescript-best-practices/SKILL.md) |
| Strip comments before review, using a reviewer that didn't write them | [`/no-comments`](../no-comments/SKILL.md) |
| Clean AI tells out of prose | [`/unslop`](../unslop/SKILL.md) |
| Write docs, an RFC, a README, a PR description, or a commit message to a standard | [`/technical-writing`](../technical-writing/SKILL.md) |
| Hear the last reply again in plain words | [`/bro`](../bro/SKILL.md) |
| Give agents a scripted way to drive the app and prove behavior | [`/create-verification-skill`](../create-verification-skill/SKILL.md) |
| Bring a verification skill and its feature map back in line with the app | [`/maintain-verification-skill`](../maintain-verification-skill/SKILL.md) |
| Formally verify a race, invariant, or other property that tests rarely reach | [`/create-formal-verification-skill`](../create-formal-verification-skill/SKILL.md) |
| Bring formal verification back in line with changed code and distinguish drift from bugs | [`/maintain-formal-verification-skill`](../maintain-formal-verification-skill/SKILL.md) |
| Catch up with a silent subtitled slide video when rendering and frame inspection are available, plus waiting decisions | [`/ketchup-video`](../ketchup-video/SKILL.md) |
| Review a TLA+ model or unverified sketch in reader-facing states, with per-rule paths and explicit checker, rendering and replay limits | [`/statechart`](../statechart/SKILL.md) |
| Vet a performance number before reporting or acting on it | [`/benchmark-checklist`](../benchmark-checklist/SKILL.md) |
| Run a large or cross-cutting change, or one to review after stepping away | [`/figure-it-out`](../figure-it-out/SKILL.md) |
| Keep a decision log during a run, and review it afterward | [`/show-me-your-work`](../show-me-your-work/SKILL.md) |
| Choose supported models and reasoning budgets for each role | [`/setup-pstack`](../setup-pstack/SKILL.md) |
| Turn their own working habits into a personal mode skill | [`/automate-me`](../automate-me/SKILL.md) |
| Turn what a finished task taught into skill edits | [`/reflect`](../reflect/SKILL.md) |
| Stop agents from repeating the same mistakes in this repo | [`/correct`](../correct/SKILL.md) |
| Audit agent-facing prose and test what remains | [`/no-prose`](../no-prose/SKILL.md) |
| Explain the unsupported bot/webhook runtime and required dependencies | [`/make-bot-ui`](../make-bot-ui/SKILL.md) |
| Find their way around pstack | `/poteto-help` |

If an exposed skill is missing from the table, discover it through the host's skill catalog or documented local skill directory, read its frontmatter, and route by its description. Do not assume cloud resources are sibling filesystem paths. The `principle-*` directories are covered under principles below.

Close calls:

- `/how` briefs one read-only worker to explain the code, with a labeled direct fallback when delegation is unavailable. `/why` answers from the decision record, cites evidence and separates inference from fact. `/teach` uses them when useful and explains the result plainly. Normal implementation playbooks trace the code directly rather than automatically routing through `/how`.
- `/arena` gives every worker the same brief and merges the best parts. `/swarm` splits work into slices or a race and returns one report.
- `/architect` sketches two designs before authorized implementation. Design-only requests and explicit checkpoints stop before implementation; large or contested designs use Arena.
- `/interrogate` reviews the diff. `/blast-radius` looks for breakage outside the diff and proves the one fact that makes the change safe.
- `/recall` rebuilds context across recent chats. Resuming one specific chat or branch is the Session pickup playbook.
- `/figure-it-out` designs one rigorous run. The Autonomous run playbook drives one task to a finish condition.

Not included in this skills-only adaptation: companion cleanup/control plugins, persistent loop execution, model installation or entitlement changes, native agent registration, and webhook bot hosting. Setup can record accepted role/model/effort preferences; it cannot add host capabilities. The two Autopilot routes are explicit unsupported-runtime explanations, not claims of unattended execution. A similarly named skill exposed by another plugin is not this package's implementation.

## Playbooks and principles

Playbooks are step lists inside `/poteto-mode`, not skills, so they have no slash command. Inside `/poteto-mode`, describing the task picks one, and these phrases name one directly:

- "babysit this pr" or "check on pr 123" runs Babysit. It drives the PR to merge-ready and stops there. It doesn't merge unless the user asks to merge, land, or ship.
- "land the stack" runs Shipping.
- "take over this branch" runs Session pickup.
- "pause safely" runs Pause safely.
- "full autopilot on this queue" runs Autopilot-full. "stack them, don't ship" runs Autopilot-stack.
- "run the eval playbook" runs Eval.

Without `/poteto-mode`, a phrase such as "babysit this pr" can select another available workflow. The Playbooks section of [`poteto-mode`](../poteto-mode/SKILL.md) lists every playbook and when it applies. [Guide page 6](https://github.com/cursor/plugins/blob/df581122cde17e6e27686b5a448bde23e4ad4318/pstack/docs/guide/06-verify-and-ship.md) covers opening, babysitting, and landing a PR.

pstack has no planning skill. Use the host's actual planning surface when available. For work that spans phases or stacked PRs, asking `/poteto-mode` for a plan runs the [Multi-phase plan playbook](../poteto-mode/playbooks/multi-phase-plan.md), which writes the plan and doesn't implement it. For a design question, `/architect` sketches alternatives; Prototype tests experimentally answerable choices within scope.

Principles are one-rule skills that `/poteto-mode` reads and cites in its replies. The user rarely invokes one. They steer with the names instead, as in "apply prove it works. show me the real output." Typing `/principle-<name>` still loads one on demand. [Guide page 8](https://github.com/cursor/plugins/blob/df581122cde17e6e27686b5a448bde23e4ad4318/pstack/docs/guide/08-principles.md) lists them.

## Fix a run that went wrong

| Symptom | Fix |
|---|---|
| The mode stopped applying after a few turns | Persistent mode UI is host-specific. Start each new task with `/poteto-mode`. |
| A question got treated as the next step of the last task | Say "new task", or say the turn doesn't need the mode. |
| A new model choice had no effect | Check that the role preference was accepted, is present in this session, and still matches supported host controls. Inherited aliases keep the parent's model and effort; a saved file alone does not guarantee loading. |
| Runs cost more than expected | See the cost paragraph under Get set up. |
| A skill didn't load on its own | Only `/setup-pstack` loads from the user's words. The others load when the user types them or when `/poteto-mode` runs them, and it doesn't run every skill. |
| Parallel agents overwrote each other | Give each writer its own worktree or other isolated output location. Verify the host's isolation; separate workers may share a filesystem. |
| An overnight run moved but finished nothing | A supported authorized scheduler and a checkable predicate are required; this package does not supply background execution. See [guide page 7](https://github.com/cursor/plugins/blob/df581122cde17e6e27686b5a448bde23e4ad4318/pstack/docs/guide/07-overnight.md). |
| The reply claims success from a green build | Ask for the real command, flow, stored value, or profile. That's the prove-it-works principle. |

For a run that drifts, [`references/prompting.md`](references/prompting.md) has one-line steers. [Guide page 10](https://github.com/cursor/plugins/blob/df581122cde17e6e27686b5a448bde23e4ad4318/pstack/docs/guide/10-recipes-and-pitfalls.md) has more pitfalls and the recipes worth copying.

## Make pstack my own

- [`/automate-me`](../automate-me/SKILL.md) drafts a personal mode skill from the user's own history, to use alongside `/poteto-mode`.
- [`/reflect`](../reflect/SKILL.md) after a session turns its lessons into skill edits the user approves.
- `/poteto-mode write a skill for <workflow>` runs the authoring playbook. The eval playbook tests a skill change blind.
- Fix a misbehaving skill in its own PR, not inside the feature work where it went wrong.

[Guide page 9](https://github.com/cursor/plugins/blob/df581122cde17e6e27686b5a448bde23e4ad4318/pstack/docs/guide/09-make-it-yours.md) covers each of these.

## Reply

Lead with the answer. Give at most one example prompt in a code block, adapted from [`references/recipes.md`](references/recipes.md) when one fits, then the link to that file. Keep it short unless the user asked for the whole map.

Linked upstream guide pages describe Cursor behavior. Treat them as attribution and background; the adapted skills and host contract govern executable steps here.
