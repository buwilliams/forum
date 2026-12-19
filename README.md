# Forum · Who has to ask twice?

First review for the founder · 19 December 2026

**Start with the last time an expert changed someone's mind.** Could the expert see what the team understood, correct it and learn what happened on the next attempt? Where did the person directing production have to carry the message? My first hypothesis is that we can remove much of that carrying while keeping the moment when someone takes responsibility for a decision.

The strongest case I found cuts both ways. An owner did relay a review. The existing records already let me follow one complaint all the way to a second check. I still can't tell whether the reviewer agreed with the remedy or a customer finished the work. I'd investigate those two gaps before drawing conclusions about a shared backlog.

## What we can reconstruct

**One recorded decision in a related product.** These are observations of revisions in the local Ratio PAS history. The first account came through the owner. I didn't observe the review.

1. On November 25 industry reviewers described getting lost during an endorsement. They could follow the steps on a quote, but the action to commit an endorsement was elsewhere. See Ratio PAS `5b24a370b`, `docs/feedback.md`, F-24 point 13.
2. The owner approved changes after triage. Seven jobs were added and nine previously done jobs reopened, including the endorsement job J-54. Some requests, including an external lookup, were deferred. See `1a393f038`, scope and feedback changes.
3. Production moved actions onto the corresponding steps (`c83ff7c79`, explicitly citing point 13). Gate 29 recorded functional tests passing for all 16 affected jobs, with speed still failing overall (`f5e370aed`). A separate recheck on development version `a873aa1a0` counted J-54 among 15 done. Two wording issues kept J-118 open (`9ac028326`).

**What that changes.** A person reporting confusion can supply a comparison that production can revisit. The team could have fixed the location of one button and missed the need to see the sequence. Ask the reviewer to try an unfamiliar endorsement and explain the next step without prompting. The records establish traceability and a relay. They don't measure its cost, establish who should approve another team's scope or show that the reviewer needed another place to work.

**Other evidence and limits**

- **Founder report.** Forum SAY-1 matches `spec.md` revision 1. In “What prompted this work” the founder recalls requests for several users, central records and a backlog, interest in Outcomes and repeat planning meetings, and a strategist's team-by-team adoption idea. The demo invitations I found establish scheduling only. I found no participant account of a lost decision in the Forum checkout, conversation or targeted mail and Drive searches. Neither agreement nor motive can be inferred from attendance.
- **Related study.** In Provost `a404e4b`, `jobs.md` §1, 107 entries brought in outside information. Those include billing data. Even perfect collaboration among colleagues would leave some of that work. In six of fourteen status queries examined the answer already existed. Finding evidence can be the problem even when recording it works. This earlier single-owner study misses work outside sessions.
- **Intended practice.** The founder's [team proposal](https://provost.fly.dev/ai-native/) (local `promo/site/ai-native/index.html` at the same Provost revision) pairs daily business judgment with production direction. Sales and Operations join demos, Operations can refuse live use, and a leader oversees investments. The presentation describes an expert pairing, while leaving Operations design open. We lack evidence for the daily cadence, continuing membership or authority across teams.
- **My interpretation.** Below I apply the first three steps of Provost's `design-process.md` and the job/evidence distinction in `jobs.md`. The responsibilities follow Forum §1 in order, the boundaries draw on §2 and the invented cases extend §3. All friction, proposed authority and tests below are hypotheses unless tied to a record above. No Forum trial has run.

## Who needs what from whom?

Read each row as a claim to challenge. Pick one, name the last person who actually made that call, and find an instance where the proposed sign of success misled them.

In every row the agent needs authorized access to the named evidence. Forum would have to preserve the indicated material with author, time, original wording, revisions, relationships and audience, keeping interpretations distinguishable. A correction leaves the earlier reasoning intelligible. Access limits apply to people, agents and what they pass along.

**Only the orchestrator's explicit adoption within delegated limits starts or revises the production Contract in Provost.** The other jobs can inform that decision or use production evidence. A recommendation, customer promise, corrected example or Operations refusal alone never starts work. These are proposed divisions of responsibility to verify.

### Business lead · What would count as getting it right?

| When and where work sticks | Human judgment and help needed | Agent work and evidence Forum preserves | Sign it worked |
|---|---|---|---|
| A solution request hides the difficulty | Ask the practitioner to replay the failure and the buyer to explain the stakes. Define success. | Compare the original attempt and expected result with the proposed remedy. | Practitioner recognizes the problem even if the remedy changes. |
| Experts give incompatible answers | Ask each for a case where the other answer fails. Decide where each rule applies. | Contrast examples and keep exceptions, dissent and unresolved cases. | Another expert can classify a fresh case or identify a gap. |
| Priorities return at every meeting | Weigh sales evidence against effort from production and running cost from Operations. Recommend what waits within sponsor limits. | Compare estimates and confidence. Retain rejected options and reasons to reconsider. | The next request gets a reason and a condition for review. |
| A demo looks wrong and the case gets lost | Show the orchestrator the exact divergence and judge the retry. | Match expected and actual steps to both versions, as in F-24. | The lead can show whether the same case improved. |

### Orchestrator · What can I responsibly set in motion?

| When and where work sticks | Human judgment and help needed | Agent work and evidence Forum preserves | Sign it worked |
|---|---|---|---|
| Taking up an Outcome prompts repeat interviews | Use the lead's examples and Operations' limits to judge readiness. | Assemble agreed intent, disputed cases and applicable constraints with sources. | Only a genuinely unresolved question goes back. |
| A demo invalidates yesterday's reading | Ask the author about the new fact and the lead about its consequence. Decide whether work can continue. | Compare the last adopted revision with the new account and identify affected assumptions. | The orchestrator can name what is at risk before acting. |
| Agreement has to cross into production | Check delegation and explicitly choose the scope, examples and limits to adopt in Provost. | Prepare permitted excerpts with origin and revision. Keep the relation to the accepted Contract and any omissions. | Production can recover the exact basis without retyping it. |
| A build awaits knowledgeable eyes | Choose a permitted trial with the lead and original reporter. Decide which findings warrant revision. | Match production version and cases to reviewers and relate replies to checks. | The reporter sees the disposition and can dispute it. |

### Go-to-market · What can I tell the customer?

| When and where work sticks | Human judgment and help needed | Agent work and evidence Forum preserves | Sign it worked |
|---|---|---|---|
| A buyer's words turn into a sales forecast | Ask about the purchase condition and separate it from one's own estimate. | Extract the buyer's circumstances and compare with the dated sales inference. | A colleague can tell which claim the buyer made. |
| Similar requests inflate apparent demand | Compare practitioner attempts with the business lead before combining opportunities. | Group by failure point and keep counterexamples and separate buyers. | A second sale isn't counted on a remedy that misses its need. |
| A callback is due and a promise is unclear | Check the authorized offer, Operations decision and actual access. Own the reply within mandate. | Reconcile request, exact undertaking, availability and outstanding follow-up against correspondence. | The buyer hears an accurate answer and knows who owes what. |

### Operations · Can we serve this customer?

| When and where work sticks | Human judgment and help needed | Agent work and evidence Forum preserves | Sign it worked |
|---|---|---|---|
| A late standard forces rework | Determine applicability from customer circumstances and intended use with the lead. | Match current standard and exceptions to required proof. | Production knows before trial what evidence will count. |
| A green check is mistaken for permission | Inspect version-specific evidence from production and accept or refuse within remit. | Compare proof to requirements. Keep customer, version, decision, gaps and remedy. | The team can explain the refusal or exact limits of acceptance. |
| A fix closes while the customer is stranded | Obtain the attempt from support or the practitioner. Direct recovery and verify it with them. | Correlate permitted incident details, version, response and retry. | The customer resumes work or someone still owns recovery. |

### Portfolio leader · What merits another investment?

| When and where work sticks | Human judgment and help needed | Agent work and evidence Forum preserves | Sign it worked |
|---|---|---|---|
| Proposals omit future cost | Compare expected return with sales confidence and costs to build, run and change from both teams. Allocate within mandate. | Compare ranges, assumptions and missing costs on the same horizon. | The leader can say what would reverse the choice. |
| Two teams rely on the same scarce capacity | Hear both commitments and settle only the conflict teams cannot resolve. | Trace dependencies, dates and consequences for each alternative. | Both teams can state the trade and who must renegotiate. |
| Progress obscures weak results | Ask for actual use, returns and operating costs. Continue, redirect or stop funding. | Compare actuals with the original bet, including unknown results. | Teams know their limits without daily sponsor direction. |

### Practitioner · Can I finish the work?

| When and where work sticks | Human judgment and help needed | Agent work and evidence Forum preserves | Sign it worked |
|---|---|---|---|
| A failure has to be described repeatedly | Choose what can be shared with a trusted contact. Explain the intended task and surprise. | Arrange permitted steps, context and expected versus observed result. | The lead can replay the failure without a second telling. |
| A paraphrase changes the meaning | Review the interpretation returned by that contact and correct one's own account. | Show the disputed passage beside its source and revise dependent conclusions. | The correction reaches the person deciding before commitment. |
| A promised change arrives | With access confirmed by Operations, retry the real task and judge usefulness. | Compare attempts, assistance, time and remaining obstacle on the identified version. | Completion is demonstrated or the exact block survives. |

A **buyer** may be deciding whether a bid qualifies while a practitioner needs to finish by close of business. A buyer can confirm a purchasing condition without certifying usability. Ask for both the bid condition and a work sample before splitting out a permanent role. A practitioner outside Forum could reply through their existing sales contact with a redacted example and receive the revised interpretation the same way. Confirm what may leave the account, including identifying details in screenshots.

**Where the team model could break.** A solo founder may own sales, business and production. Remove the briefing between those roles and see whether they still need to distinguish a casual offer from a production decision a week later. A shared Operations team may need to intervene before a demo. A customer may rely on a broker for recovery long after the original team disbands. Trace who actually follows up before assigning that responsibility to a new role. F-24 supports expert involvement and reopening work, but doesn't establish that every expert needs a seat at every meeting.

## Can a colleague reconstruct the decision?

### The quote that still takes two sittings

Fictional walkthrough from Forum §3. All additional facts and delegations are invented for this exercise.

1. **Compare attempts.** Prospect A retypes 500 locations. Sales proposes spreadsheet import. B already imports and spends hours locating errors. The lead suspects a common goal of completing a quote in one sitting. Ask each practitioner to walk from the file they receive to a usable quote. Compare file compatibility, first failed step, time spent locating and correcting errors, restarts and final output. If both retype after rejected rows, recovery could help both. If A cannot even load the file, recovery misses A. If A's buyer requires a particular format regardless of elapsed time, test that separately.
2. **Choose under a limit.** Assume capacity for one change. A new format could qualify A but leaves B searching. Better recovery could save B hours with no benefit to A. Doing nothing preserves capacity for another obligation and leaves both burdens in place. Sales favors the prospect. The lead chooses recovery within the sponsor's allowance because B's repeated loss is known in this story and A's file is still unseen. Sales has authority to promise a follow-up only. A delivery promise would require the commercial signer's agreement and a credible production estimate. The orchestrator alone commits production effort.
3. **Leave an explanation.** An absent colleague should be able to say “We chose B's recovery first. Sales still thinks we risk losing A. We owe A a call, and we will reconsider import when we see an incompatible file or a firm purchase condition.” Preserve the dated decision and decider, both original accounts, the rejected options, capacity assumption, dissent, callback owner and agreed trial. For B, try from opening a representative file through producing a correct quote in one sitting without staff intervention. Confirm with B what ends a sitting.
4. **Challenge the assumption.** The orchestrator adopts the agreed case in Provost at revision one. An agent has inferred that B can locate the bad row but slowly. B replies through Sales with a permitted example showing that the row is already highlighted and resubmission erases earlier fixes. Sales returns the original passage and disputed reading to B. The agent compares both, retracts the diagnosis and cites the correction in a new account. B confirms the reading. Forum retains the disagreement and which decision used it. The lead brings the changed diagnosis directly to the orchestrator, who compares it with the adopted case and acknowledges that faster search alone would fail. The lead revisits the remedy. The orchestrator decides whether to pause affected work and explicitly revise the Contract to include preserving fixes. If production has independently changed, compare both versions before adoption. If access was withdrawn, stop sharing the source and seek an authorized restatement. Never silently substitute a stale copy.
5. **Follow the result.** Production can report checks passed on a named build. Operations still withholds live acceptance pending recovery evidence. Once satisfied, Operations can authorize that version for B. Sales can claim availability only after B actually has access. B then tries it and still cannot finish because final validation restarts the session. The attempt contradicts success even if fixes survived. Operations owns immediate recovery and can reconsider live use. The lead reopens the claim that the chosen remedy enables completion, the practitioner supplies the failing final step, Sales corrects the account update and the orchestrator reassesses production. Revisit A's deferral separately if evidence about A changes.

### Three other ways the decision could go

Each column follows one invented case down through the same five turns. Assume the duties above except where explicitly changed.

| Turn | A promising idea dies | Operations mandates recovery | A team without Provost |
|---|---|---|---|
| Compare | Sales sees demand for alerts. A buyer asks for fewer late renewals. An agent compares missed dates with an existing reminder service and finds unanswered alerts. | Support reports a lost draft. Operations supplies a restore standard. An agent compares affected versions with incident records. | A buyer requests export. Staff show a reconciliation delay. An agent compares sample outputs and finds missing reference numbers. |
| Choose | Sales favors new alerts. The sponsor compares their running cost with assigning existing alerts or doing nothing and stops investment after the buyer declines to pay. | The lead favors a warning. Operations refuses live use without a demonstrated restore. Either fund restoration or keep the service offline. The sponsor funds it. | Staff favor export. The lead chooses adding references to the existing statement over a new export or continued manual matching. A delegated maintainer accepts the work in the team's usual plan. |
| Explain | Keep the buyer's reply, Sales dissent, sponsor's reason and condition to reopen. Sales owes a reply. No build is authorized. | Keep the standard, refusal, dissent, version and proof required. The orchestrator commits a restore case. Sales makes no live date promise. | Preserve both examples, dissent, decision and maintainer's agreed case with the existing plan. The buyer gets a trial commitment only. |
| Reconsider | A second buyer offers to pay. An agent flags the changed assumption to the sponsor, who requests cost evidence before reopening. Production stays untouched. | A practitioner shows that attachments vanish. The agent ties the example to the old test. Operations clarifies the standard and the orchestrator revises the trial explicitly. | A clerk reports duplicate references. The agent shows the conflict to the lead and maintainer. They agree to test across branches and the maintainer revises the plan. |
| Verify | No build, approval or availability to claim. Ask whether assigning existing reminders reduced misses. If unknown, leave benefit open. | Check the restore, obtain Operations acceptance, confirm access and watch the customer resume with attachments. A failed retry reopens recovery even if the gate passed. | After checks and local operating approval, confirm staff received the statement. Observe matching across branches. A remaining mismatch goes back to the lead. |

**What might disappear?** If Sales already tracks the callback and the buyer's answer, leave them there. Dropping a backlog ticket for the abandoned idea saves copying and grooming. Someone still has to tell the buyer. If Operations' existing review carries the refusal and proof, skip a meeting to recite it. Keep the dispute over applicability. Without Provost the production transfer disappears entirely. If the usual plan already carries the corrected case and staff can verify it, Forum may have no job there. In the quote case, try removing the orchestrator from scheduling and forwarding while keeping the deliberate production decision.

## Four ways to find out whether Forum helps

Proposed comparisons only. Start with a recent decision handled the usual way. With permission, replay comparable cases using the proposed division of labor, alternating order and using different readers to limit recall. Keep the same access limits. Record elapsed time, repeat questions, relays through the orchestrator and work shifted to others. A faster wrong answer or an unauthorized disclosure fails the comparison. A rehearsal can expose mistakes. Actual customer benefit requires real use.

| Question | Trial and observable evidence | What would count against the proposal? |
|---|---|---|
| Can someone who missed it explain why? | Have an absent colleague independently identify the choice, decider, rejected alternative, dissent and reopening condition. Compare citations with the dated originals and decider's account. | They need a private briefing, miss dissent or turn a callback into a promise. |
| Can a contributor correct the reading? | With consent, introduce a mistaken paraphrase during rehearsal. Have an outside contributor contest it. Follow original, correction, revised interpretation and acknowledgment by the affected decider before action. | The contributor must join, the original disappears or the old reading still directs work. |
| Can the orchestrator act without re-entry? | Observe an authorized adoption and a later contradiction. Compare intent, examples, constraints and revision in the actual Contract against the selected evidence. Count retyped facts and interviews. | Any lost constraint, unnoticed change, duplicate entry or work started by exploration. A paper exercise cannot prove transfer. |
| Can the group tell if the customer benefited? | Agree on the finish point first. Compare similar real attempts before and after on a known available version. Collect correct output, time, interruptions, help and failures with practitioner confirmation. Ask the group to classify success, failure or unknown independently. | They call a passed check success, omit abandoned attempts or infer improvement without a baseline. Correctly reporting a failed quote demonstrates learning while the customer goal remains unmet. |

## Four questions for the first review

1. **For the person who wanted a shared backlog, what happened the last time you needed one and what was at stake?** Show the last message and what happened next. A missed promise points to follow-up, a funding collision to comparison, an ignored objection to who gets heard. If the existing meeting worked, identify what to leave alone.
2. **Whose word actually bound the team the last time sales, production and Operations disagreed?** Trace the offer, scope decision, refusal and any override. This would change who can promise, prioritize, grant an exception or reopen each decision.
3. **When did a buyer and practitioner last disagree about success, and how did a correction get back?** Ask for the before and after accounts and what could be shared. This could separate purchase from use or reveal an intermediary with independent duties.
4. **Who last checked that the customer recovered after a change went live?** Follow the attempt through any team change. If nobody knew, continuity may be the missing responsibility. If support already knew, find who couldn't learn it and why.

For each answer, keep the example that contradicts this draft alongside the one that supports it. Revise the disputed responsibility first. Product structure, interfaces, software choices and Release plans remain open.
