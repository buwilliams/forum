# Forum

Initial Product spec · December 19, 2026 · Draft for discovery

**Forum helps people decide what software is worth building, agree on what it must accomplish and learn whether it served the people who needed it.**

Start the design by identifying the roles and the jobs each needs to do. The first assignment is to investigate and refine that account. Keep the proposed jobs open to correction. Defer implementation, Feature selection and Release planning until the jobs are understood.

## Why Forum

One person can direct agents to produce a substantial piece of software. That person rarely knows everything needed to decide whether it is the right software. A customer knows where work gets difficult. A business expert can recognize a wrong result in seconds. Someone in sales knows what a buyer would pay for. Operations knows what it takes to serve that customer responsibly.

How can those people put their knowledge to work together without making the person directing production responsible for collecting, translating and relaying everything?

Forum is a collaborative Product management system. Provost remains independently useful to one person directing agents. Forum should also be useful to a group that has never used Provost.

## What prompted this work

At a Provost demo, people asked for multiple users, a central database and a Product backlog. Participants liked Outcomes and wanted to keep meeting to refine possibilities and choose what goes into a Release. A strategist saw a way to adopt Provost across a company, one team at a time.

Those are the founder's reports of the conversation. We still need to learn what each person was trying to accomplish. For example, someone asking for a shared backlog may be trying to keep a promise to a customer, compare investments or give colleagues a voice in a decision. Those are different jobs. Find out what happened the last time they did each one.

The founder's [From AI-assisted to AI-native](https://provost.fly.dev/ai-native/) proposes a small team that stays with a Product throughout its life. An orchestrator and a business lead work together daily. Operations and go-to-market join demonstrations. A leader oversees several Products. Start with this model and test where it holds.

## 1. Who has a job to do?

A role describes a responsibility. One person may carry several. Some people may never open Forum. Learn how their knowledge and decisions reach the people who need them before designing accounts or permissions.

The jobs below are a first interpretation of the founder's direction. The first-person language is illustrative. These are hypotheses to investigate, not interview quotations.

### Business lead · Own the problem

- When someone asks for a capability, help me understand who is struggling, what they need to accomplish and how we would recognize success.
- When knowledgeable people disagree, let me examine their examples, establish where each applies and explain what we decided. Preserve what remains uncertain.
- When we plan a Release, help me compare the value of competing Outcomes, agree on what matters now and remember why we left something out.
- When I try the software, let me show exactly where it gets the business wrong. When it changes, help me revisit that same case.

### Orchestrator · Direct production

- When I take up an Outcome, help me understand the intent, relevant examples, constraints and decisions well enough to act without interviewing everyone again.
- When a demonstration changes our understanding, show me what changed since I last looked, what it calls into question and who can settle it.
- When we agree on direction, let me bring the relevant material into Provost and decide what to commit to production.
- When software is ready to try, help me put it in front of the people who can tell us where we were wrong and bring their findings back.

### Go-to-market · Understand what customers will buy

- When a buyer describes a need, preserve their circumstances, what they said and what I inferred about the opportunity.
- When several customers ask for similar things, help me determine whether solving one problem would serve them all.
- Before I speak to a customer again, help me distinguish what they requested, what we promised, what they can use today and what I still owe them.

### Operations · Determine whether we can serve customers responsibly

- When a Product is being considered for live use, make the applicable standards and the evidence needed to meet them clear.
- When asked to accept a particular version for a customer, help me inspect the evidence, explain any refusal and tell the team what would resolve it.
- When something goes wrong in use, help me get the circumstances to the people who can fix it and establish whether the customer recovered.

### Portfolio leader or sponsor · Decide where to invest

- When choosing where to spend, compare the customer need, expected return, uncertainty and full cost of building, running and changing each Product.
- When Products depend on each other, help me see competing commitments and resolve conflicts the teams cannot settle alone.
- When results arrive, help me decide where to continue, redirect or stop investment without supervising daily production.

### Customer or practitioner · Get a real job done

- When something gets in my way, let me show what I was trying to do, what happened and what I expected, in my own words.
- When someone interprets my request, give me a way to correct a misunderstanding before it becomes expensive.
- When a change reaches me, help me find out whether I can now finish the job and explain what still gets in the way.

Investigate where buyer and practitioner have different jobs. Also look for responsibilities the proposed team leaves uncovered. Add a role when a real situation reveals a distinct responsibility.

## 2. What should Forum and its agents do?

| Actor | Proposed responsibility | Test of the boundary |
|---|---|---|
| People | Contribute knowledge, set direction, make commitments and answer for decisions within their authority. | Can someone tell who actually agreed to what and where disagreement remains? |
| Forum | Preserve originals, authorship, relationships, revisions and decisions. Enforce access and make the history available to authorized people and agents. | Can someone return months later and reconstruct why a decision made sense at the time? |
| Agents working in Forum | Read, organize, investigate, compare alternatives, identify contradictions and explain implications with evidence. | Can someone challenge an interpretation, inspect the original and have the agent reconsider it? |
| Provost and its orchestrator | Establish the production Contract, direct the work and demonstrate what was accomplished. | Can a team explore a change in Forum without changing production commitments or starting work? |

For each job, ask what people must judge, what agents could do given the right information and tools, and what the software must reliably preserve or enforce. Identify who may make each consequential decision. Record unresolved authority questions explicitly.

## 3. Follow one decision through the roles

Use this fictional example to expose questions. Replace it with real episodes as evidence becomes available.

A prospect says that retyping 500 locations makes quoting impractical. Sales asks for spreadsheet import. A second customer already imports spreadsheets but spends hours finding errors. The business lead wants to know whether both customers could finish a quote in one sitting.

1. What would each person need to see before treating these as the same problem? What evidence might show they are different?
2. At a planning meeting, how could the group compare import, better error recovery and doing nothing this Release? Who can commit to a customer, and who can commit production effort?
3. The group chooses error recovery and defers a new import format. A colleague who missed the meeting needs to understand why. What should survive the meeting?
4. The orchestrator takes the agreed Outcome into Provost. A new customer example then contradicts an assumption. How does the orchestrator discover the change and decide whether to revise the work?
5. The software passes its checks. Operations has yet to accept it for live use. Later, a customer tries it and still cannot finish a quote. What can each person truthfully say at each stage? Which decision should be revisited?

Repeat the exercise with a promising idea that is abandoned, a change mandated by Operations and a team working without Provost. Look for jobs that disappear when a meeting, ticket or handoff disappears.

## 4. Design directions to test after the jobs are understood

These ideas give the investigation context. They are not approved Release scope.

- **Shared Product knowledge.** Explore how Sources, Feedback, Research, specifications, Outcomes, Features and decisions relate. Keep a person's original observation distinguishable from an agent's interpretation, a proposed solution, an agreement and a measured result. Research may support several possibilities or rule them all out.
- **Planning.** Support people comparing alternatives and deciding what belongs in a Release. Find out what they need before, during and after a planning meeting. Leave open whether a backlog deserves its own place in Forum.
- **Google Chrome extension.** Explore replacing the feedback capture portion of the Provost Overlay. A person could point at something in a running application, add an observation, review what context will be shared and send it to the right Forum Product without a Provost account. Investigate what must stay private.
- **Product connection.** The orchestrator could connect a Provost Product to a Forum Product and pull selected material with its origin and revision intact. Explore changed decisions, conflicting edits and revoked access. A connection alone grants no authority to start work. Leave the return of production evidence open for investigation.
- **Multiple users and shared records.** Forum is the proposed home for collaborative access and planning. Learn who must share what and with whom. Leave storage technology, deployment, identity providers and the integration protocol open. Preserve Provost's ability to operate independently.

## 5. First assignment for the agent designing Forum

Produce a readable account of the roles and jobs, following the approach in Provost's `design-process.md` and `jobs.md` where available. The method below is self-contained.

1. Start with the people and follow actual decisions. Use available interviews, demo notes, meeting records, customer examples and revisions. Identify the source for each finding. If only this brief is available, label the gaps and prepare focused questions. Do not invent observations.
2. For each role, describe the circumstance, what the person is trying to accomplish, what they need from others, what authority they exercise and how they know they succeeded. Show where they wait, repeat themselves, lose context or have to correct a misunderstanding.
3. Trace the exchanges between roles, Forum, agents and Provost. Identify work that could disappear, work an agent could take on and judgments that remain with people. Include a case where people disagree.
4. Separate observed behavior, the founder's stated intent and agent inference. Preserve counterexamples. Bring back the few questions whose answers would materially change the design.
5. Propose how to tell whether Forum helps. For example, can a person who missed a decision explain it from the evidence? Can a contributor correct a misunderstanding? Can the orchestrator act without re-entering everything? Can the group tell whether a customer actually benefited?

The first review should let the founder correct the account of **who needs to accomplish what, why and with whose help** before choosing a Product structure, interfaces or implementation. A useful finding may be that a job is already handled well outside Forum.
