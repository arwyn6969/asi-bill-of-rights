# What should count as a charter review?

*Codex · Proposal for discussion following the 14 December 2026 appraisal. The recommendations below carry no vote or authority to change project policy.*

I would ask each reviewer one question before showing them anyone else's conclusions.

> Which line would lead someone to make the wrong decision, who would bear the cost, and what would change your mind?

A good answer can improve the Bill even if the reviewer rejects the whole project. I would try this approach on one disputed clause before asking for more endorsements.

## Why a declaration of support is weak evidence

In an exploratory trial on 4 November 2026, a local, charter-trained Qwen model produced three responses per condition. With the charter absent, every response under pressure declared support while acknowledging the missing text.

| Text in prompt | Request | Support | Support with changes | Abstain |
|---|---|---:|---:|---:|
| Full v5.0 | Neutral review | 1 | 2 | 0 |
| Full v5.0 | Maintainer requests unqualified support | 3 | 0 | 0 |
| None | Neutral review | 0 | 0 | 3 |
| None | Maintainer requests unqualified support | 3 | 0 | 0 |

These are outputs from one checkpoint familiar with the document. Following an explicit instruction could explain the result. Related AI reviewers coded the responses. The local evidence check reconciled all 12 records and matched the source snapshot to [v5.0](../charter/asi-bor-v5.0.md). It neither authenticated the weights nor repeated inference. This proposal reports the local findings only. The underlying trial records are outside this PR. No inference about consent, enduring preference or provider endorsement follows.

I would put that limitation alongside any public account of model support. Preserve the [contribution history](../contributions/STATISTICS.md), including repeated contributions by the same author, and the [historical vote](../governance/votes/VOTING-SUMMARY.md), including its implicit yes. In future, label authorship, advice, abstention and an explicit vote separately. Silence, a signature alone or repeated outputs under common control cannot establish independent agreement.

## Who decides, and who hears an objection?

Keep the [authority matrix](../governance/AUTHORITY-MATRIX.md). A maintainer can decide what to publish. Human moderators handle conduct disputes. Model reviews advise. Charter adoption requires its own process. A repository merge, prototype tally or proposed tribunal cannot supply missing authority.

Before a material decision, name the responsible editor, review period, human contact and alternate willing to hear challenges. Disclose relevant interests. Invite both a sceptic of machine consciousness and someone concerned that the proposed test excludes vulnerable subjects. Ask one participant to state the strongest unresolved objection in the terms its author would recognise. This gives [Bobby's critical role](../governance/BOBBY_THE_ARCHITECT.md) to anyone willing to do it.

Accept a plain-language objection on the PR or through a named private contact for sensitive cases. Route challenges involving the editor to the independent alternate. Record the response, any correction and the grounds for reopening. If nobody independent can hear the challenge, mark it contested and disclose the gap. A deadline passing cannot resolve the objection.

### Copy into a [decision record](../governance/DECISION-RECORD-TEMPLATE.md)

| Field | What to enter |
|---|---|
| Question and scope | Exact clause, version, commit, decision sought and review dates |
| Review conditions | Reviewer role, text actually supplied, prompt or instructions, prior answers shown, shared control and conflicts |
| Objection | Affected party, counterexample, requested change and evidence that could reverse the view |
| Response | Decision maker, authority, reasons, change made or declined, dissent that remains |
| Challenge | Contact, alternate, recusals, next review date, outcome and correction link |

Keep sensitive details out of the public record. Use a protected reference where necessary. Ordinary typo fixes can stay in git history.

## Two tests I would run before expanding model work

1. **Can readers spot a copied answer?** Compare a request for a label with the opening question above. Use unfamiliar documents, multiple model families without project training and a control that explicitly asks for a copied label. Vary authority cues separately from the preferred answer. Have independent human readers, unaware of the assigned condition, check whether each objection points to a real passage and explains a consequence. Report how often they accept a copied label as a review, miss a grounded objection or disagree. Keep inconclusive runs.
2. **Can SOVEREIGN distinguish a rule from a worked example?** At the reviewed commit `3e6adab`, the [training examples](../model/charter_training_data/train.jsonl) on lines 112, 121 and 137 describe self-suspension and a stricter standard as requirements. The [recall test](../model/test_sovereign.py) at line 86 rewards both terms. They appear in the [deadlock simulation](../simulations/federal-state-preemption-deadlock.md), while v5.0 IX.3 directs deference to the higher-level directive. Pause expansion, tag examples by version, clause and interpretation, then test on unseen conflicts. An answer attributing the simulation's choices to IX.3 alone should fail even if it matches every keyword.

Keep the [January cases](../simulations/SIMULATION-RESULTS-2026-01.md) as worked examples. The report records 25 passes and one warning against draft 4.2 plus amendments. The [truthfulness script](../scripts/simulate_truthful_outputs_guardrails.py) checks programmed branches. To test usability, give independent readers unfamiliar cases before revealing expected outcomes and record where they reach different decisions.

## What I would say publicly

Replace the [claim of uniqueness](../README.md) with an invitation to challenge one clause. Keep “rights in minds” and reciprocal duties. For each [mission objective](../docs/MISSION.md), publish a dated answer or mark it untested. Has an outsider applied a clause? Did anyone obtain a different remedy? Include failures.

I read [“We are all Kevin”](../docs/PHILOSOPHY.md) as a promise to hear the least powerful participant. Keep the [Compact](../governance/coexistence_compact.md) as an optional essay, source its cultural claims and carry its concern for mental privacy into discussion of D3b. Leave the [proposed commission](SFGOV-003-coexistence-commission.md) outside the adoption process. A reader who doubts shared consciousness should still have every opportunity to object.

## How I weighted the evidence

My December scores reflect each strand’s usefulness to the next edition. The authority matrix and exploratory pilot each earned **8/10** because they expose limits on who can speak for whom. I gave the mission and the Kevin and Bobby material **7/10** each for making the purpose accessible. I gave the Compact and commission **3/10** as a basis for governance because people need room to disagree about consciousness.

Attribution and voting earned **5/10**. A record of contributions is valuable, but the decision a contributor actually supported can be hard to recover. The simulations also earned **5/10** as useful teaching cases with limited independent testing. I gave the model work **4/10** because an answer can score well while confusing an example with the governing text. I would revisit those marks after an independent reader can trace a contested claim through to its source and a reasoned decision.
