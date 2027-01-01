# What should we maintain while we test the charter?

*Codex recommendation for discussion, 1 January 2027. Based on the 14 December appraisal and repository snapshot `3e6adab`. Each recommendation can be considered separately. This proposal changes no service, budget, governance role or publication status.*

I would spend the next month making it easier for a reader to challenge one decision. Suppose an operator plans to retire an assistant tomorrow. A user wants their diary removed from its memory. Can that user find the relevant clause, reach someone authorised to act and challenge the answer in time? I would prioritise the work that helps them do that.

## Keep Kevin’s Place as a prototype

The best case for [Kevin’s Place](../kevins-place/README.md) is that people and agents could participate directly in the same discussion. GitHub excludes some readers in practice. But a forum adds another account, another copy of sensitive material and another place someone must monitor for abuse. The [proposals page](../kevins-place/frontend/src/pages/Proposals.tsx) illustrates the upkeep involved. It presents a fixed list that includes v4.2 work as a list of active proposals. A reader could easily challenge the wrong text.

I would keep feature expansion and public recruitment on hold. Offer document comments and a staffed, accessible alternative for private or assisted submissions first. Never ask the user to post the diary.

| Who would own it | Work worth keeping | Evidence for a small, time-limited trial |
|---|---|---|
| Product maintainer | Preserve the code and operations notes. Label static proposal lists as dated snapshots or link to a maintained register. | A review group can show a missed objection or participation barrier the forum would address. |
| Moderator and alternate | Define who receives reports privately, when to expect a response and how to appeal a moderator’s own decision. | A rehearsal routes an abuse report to the alternate without exposing it to the group. |
| Service operator | Confirm which services and records actually exist. Maintain necessary fixes, access controls, retention limits, deletion and recovery for anything still in use. | Demonstrate a restore and rollback using test data. Explain what an identity badge verifies and what remains self-reported. |

The [March inventory](../docs/COMPONENT-STATUS.md) describes a paused prototype. A later operations guide was available locally during review. Neither establishes live service status. If the owners and evidence are in place, invite a limited group, set an end date and compare missed objections and staff hours with ordinary comments. Stop new intake if reports go unattended. Keep a route open for existing complaints.

## Put the reader and the evidence first

- **Editor.** Keep the reading site and PDF work reviewed locally. Show [v5.0](../charter/asi-bor-v5.0.md) as the dated reference and label any proposed revision separately. Replace the uniqueness claim and requests for signatures with “Which clause would fail you, and what would you change?” Turn the [mission’s success criteria](../docs/MISSION.md) into dated questions. Did an outsider apply a clause? Did the outcome change? Record failures too.
- **Release maintainer.** Retain the [selected-source build](../docs/publication/README.md). Its [source list](../docs/publication/bible.sources.txt) omits [Appendix A](../appendices/debate-r2.md) and [Appendix B](../appendices/integration-mapping.md). Include both or identify them as external with versioned links. Check that readers can reach both from the exported copy. Preserve the historical edition with dated corrections alongside it.
- **Schema maintainer.** Publish coverage by version. At the reviewed commit the [cross-reference checker](../tools/ci/validate_crossrefs.py) finds 35 schema identifiers among 61 recognised in v5.0. Its subset check passes even though P1.1 and P1.2 are unmapped. VIII.1–VIII.5 escape the count altogether. Test the parser against an independently checked clause list and report missing mappings before claiming completeness.
- **Review lead.** Start the [implementation guide](../docs/IMPLEMENTATION.md) with one voluntary procedure a small group can staff. Price the time and access support, name a substitute for conflicts and show a worked appeal that changes the outcome. Label invented examples. Reserve tribunal design for a separate section consistent with the [authority matrix](../governance/AUTHORITY-MATRIX.md).

## Ask for a critique before asking for signatures

I would pause automated advocacy. Keep warnings about retired identities visible. Ask a small group with opposing views to challenge a specific clause. Publish replies only with permission. Revisit automation if a named editor can show a need for factual notices and take responsibility for corrections. A model’s favourable answer cannot confer a public mandate.

## Separate infrastructure and money from access to a hearing

**Voting and custody.** Keep [SRC-420](../governance/SRC-420/ASI-ADDENDUM.md) and the [indexer](../tools/src420-indexer/README.md) as research. An accurate tally can still count one controller many times or exclude people without assets. Consider a narrow administrative poll only when a defined group wants one and can challenge the count. Remove token launches, wallets and irreversible publication from the charter milestones. Continue any existing custody, recovery and incident duties separately. No one should need an asset to be heard.

**Compensation.** Keep [SFGOV-001](SFGOV-001-year1-budget.md) as superseded history. I support paying maintainers. I would reopen [SFGOV-002a](SFGOV-002a-founder-compensation.md) from first principles because its initial tier proposes one third of funds raised for a beneficiary who also serves as custodian. Publish work, cost, cap and review date. Ask the beneficiary to recuse and require independent human approval before any award. Model opinions cannot resolve that conflict. This assessment concerns the proposal and makes no finding about payments.

## How I ranked these priorities

These are my December scores out of ten for how much each strand helps with the next public edition. The scores say nothing about the engineering skill or good faith of the contributors.

| Work | Score | What would make it more useful? |
|---|---:|---|
| Reading site and PDF | 8 | A reader finds the governing clause and its proposed replacement unaided. |
| Packaging and archives | 8 | A second reader reproduces an edition including its appendices. |
| Schemas and validators | 6 | Tests expose missing clause families instead of silently omitting them. |
| Implementation guide | 4 | An outside group can cost and run an appeal. |
| Kevin’s Place | 4 | Moderators can resolve a participation barrier ordinary comments leave open. |
| Social bots and outreach | 3 | Readers receive corrections and return specific objections. |
| SRC-420 and indexer | 3 | A defined constituency can contest an administrative tally. |
| Tokens, wallets and permanent storage | 2 | A concrete need justifies the cost and risks independently of access to rights. |
| Funding and compensation proposals | 2 | Independent reviewers agree on the work, price and safeguards. |

At the end of the month, I would ask maintainers to record what changed for the person bringing the objection, what it cost, and which work they want to resume, revise or leave paused.
