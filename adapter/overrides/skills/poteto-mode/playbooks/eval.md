> Apply the [host and permission contract](../references/host-contract.md). Delegation below means actual permitted host workers. If unavailable, disclose sequential execution; independent-review gates remain unfulfilled. External writes require user authorization. This playbook does not grant it.

### Eval

**You own the experiment design. Plan, blind, run, synthesize.** Skip full evals for mechanical fixes; run only controls that can change the decision.

**Non-negotiables for blinding:**

- No `eval`, `test`, `judge`, `experiment`, `rubric`, `score`, `compare`, `benchmark`, `candidate`, or `arena` in any directory, file, or prompt the candidate sees.
- The candidate prompt looks like an organic user request. State the goal, not the meta.
- No chain-eliciting cues. Don't ask the candidate to list which skills, principles, or files they applied. Ask for design notes generally and grade chain-following from code shape, not self-report.
- Sanitize directory and slug names. Use project-shaped names a user might pick.
- Don't tell the candidate other candidates exist.
- The judge can know it's judging but sees outputs by sanitized label only, never by model name.
- Comparing two variants: one judge scores both sets in a single pass on one scale, blind to which set each came from. Swap A/B order for pairwise judgments, count flips as ties, and check length bias.

**Steps:**

1. **Preregister.** Freeze variants, matched task/model cells, an unchanged control, deterministic checks, exclusions and a promotion threshold before running. Add a negative control for over-triggering and ablate multi-part changes. Hold checks and the subjective rubric back from candidates.
2. **Set up sanitized environments.** Per-candidate working dir with the variant in place. Plant any context an organic task would have: a project skeleton, the skills the candidate would naturally read.
3. **Author one organic prompt.** What a user would type. No leakage of what's being measured.
4. **Spawn N parallel candidates** on different models per the **arena** skill's Phase B. Each works in its own sanitized dir. Same prompt per task/model cell. Use at least two independent trials per cell when variance can flip the outcome; report spread and call gaps inside noise inconclusive.
5. **Grade deterministic checks first; if judgment can change the result, use one blinded judge** on a different verified model vendor per the **arena** skill's Phase C. Judge sees outputs by sanitized label and the rubric, never a model name.
6. **Verify the chain from transcripts, not self-report.** Read observable tool traces exposed by documented host access for these candidates only. If traces are unavailable, chain-following cannot be verified; record that gap. Use the traces to confirm candidates opened their assigned variant and did not read other arms or history. For dropouts and non-adherence, report all assigned outcomes before any per-protocol slice. Grade chain-following from the files it really read plus the shape of the code, never from the candidate's own claims.
7. **Read every candidate output yourself** end to end. Compare to the judge's verdict. Disagreement means a model is biased or the rubric is ambiguous. Synthesize. For judgment-heavy outcomes, include blinded control/variant pairs so the user can judge as well.

**Reply:** variant under test, rubric, per-candidate notes, judge's verdict, your synthesis, and a recommendation for whether to promote the variant.
