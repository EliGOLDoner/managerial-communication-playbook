# Co-Writing Product Docs

## When to use
- When starting a new initiative with product, business, and engineering.
- When a project has competing priorities and you need to record how decisions were made.
- When you want your design decisions and trade-offs to be visible and easy to find later.

## When not to use
- For small fixes that don't need alignment. A short note in the ticket is enough.
- As a replacement for conversation. The document records agreement. It does not create it.

## Goal
Write one shared, plain-text document that frames the problem, sets the metrics, and records the trade-offs. Every function can read it, edit it, and point to it later.

## Principle
Plain text keeps the document open to everyone. Anyone can edit it, search it, and compare versions, and nobody needs a design tool to take part. Writing things down early also turns disagreements into visible choices instead of hidden assumptions.

## Why design should co-write
- Design shapes the problem as well as the solution. Writing the problem statement together prevents building the wrong thing well.
- Trade-offs recorded in the moment are more accurate than ones remembered at review time.
- A document everyone helped write creates shared ownership, so decisions are not reopened later.
- It produces receipts: baselines, decisions, and outcomes you can add to your [impact log](impact-log-and-receipts.md).

## Who contributes what

| Function | Typically brings | Questions they help answer |
| :------- | :--------------- | :------------------------- |
| Design | User needs, research, flows, quality bar | Who is this for, what do they struggle with, what does good look like? |
| Product | Priorities, scope, success measures | Why now, what outcome matters, what is in and out of scope? |
| Business | Goals, constraints, market and customer context | How does this support company goals, what are the cost and timing limits? |
| Engineering | Feasibility, effort, risks, dependencies | What is possible, what does it cost, what could go wrong? |

Roles overlap. Treat this table as a starting point and adjust it to your team.

## The document at a glance

| Section | Purpose | Main owner (suggested) |
| :------ | :------ | :--------------------- |
| 1. Context | Why this work exists | Product |
| 2. Problem statement | What we are solving and for whom | Design and product |
| 3. Goals and non-goals | What counts as success and what we won't do | Product |
| 4. Metrics | How we will know it worked | Product, with design and engineering |
| 5. Proposed approach | What we plan to build | Design and engineering |
| 6. Trade-offs and decisions | What we chose, gave up, and held firm on | Everyone |
| 7. Risks and open questions | What could go wrong or isn't known yet | Everyone |
| 8. Rollout and measurement plan | How it ships and how we check it | Product and engineering |
| 9. Outcome and follow-up | What happened and what we learned | Everyone |

Sections 1 to 8 are written before and during the build. Section 9 is filled in after launch.

---

## Template

Copy this into a new document for each initiative.

```markdown
# {Initiative name}

**Status:** Draft | In review | Agreed | Shipped | Closed
**Last updated:** {Date}
**Contributors:** {Names and functions}
**Related goal:** {Team or company OKR / SMART goal}

## 1. Context
{Two to four sentences. Why this work exists, and why now.}

## 2. Problem statement
**Who:** {Which users or customers}
**Problem:** {What they struggle with, in their terms}
**Evidence:** {Research, data, support themes, quotes, and where to find them}
**Impact of not solving it:** {What happens if we do nothing}

## 3. Goals and non-goals
**Goals**
- {Outcome we want}

**Non-goals**
- {Something related that we are deliberately not doing, and why}

## 4. Metrics
| Metric | Type | Baseline | Target | How we measure | Check date |
| :----- | :--- | :------- | :----- | :------------- | :--------- |
| {Metric} | Input / Output / Guardrail | {Current} | {Goal} | {Source} | {Date} |

## 5. Proposed approach
{Summary of the solution, in plain language.}
- Design: {Key flows, patterns, links to files}
- Engineering: {Technical approach, dependencies}
- Product: {Scope, phasing}

## 6. Trade-offs and decisions
| Date | Decision | Options considered | Why we chose this | Design gave | Design held firm | Left behind (for now) | Agreed by |
| :--- | :------- | :----------------- | :---------------- | :---------- | :--------------- | :-------------------- | :-------- |
| {Date} | {Decision} | {A, B, C} | {Reason} | {Concession} | {Non-negotiable} | {Deferred item} | {Names} |

## 7. Risks and open questions
| Item | Type | Owner | Next step | Due |
| :--- | :--- | :---- | :-------- | :-- |
| {Item} | Risk / Question | {Name} | {Action} | {Date} |

## 8. Rollout and measurement plan
- **Phases:** {Internal, pilot, partial, full}
- **Who is affected:** {Users, support, sales, others}
- **Quality checks:** {Design QA, accessibility, usability checks}
- **Measurement:** {What we check, when, and who owns it}
- **Rollback plan:** {What triggers it and how it works}

## 9. Outcome and follow-up
- **What happened:** {Results against each metric}
- **What we learned:** {Surprises, what worked, what didn't}
- **Follow-up work:** {Next iterations, maintenance, reuse}
- **Credits:** {People and teams who contributed}
```

---

## How to write each section well

### Context
- Keep it short. Link to strategy documents instead of copying them.
- Name the goal this supports. This is the first link in the chain from your work to company outcomes.

### Problem statement
- Describe the problem in the user's terms, not as a solution. "People can't find {setting}" is a problem. "Add a search bar" is a solution.
- Add evidence: research notes, support themes, analytics. If there is little evidence, say so, and treat gathering it as a first step.
- Ask each function to review it. Disagreement here is cheaper than disagreement after the build.

### Goals and non-goals
- Non-goals prevent scope creep. They say "we considered this and chose not to."
- Each non-goal should have a short reason.

### Metrics
- **Input metrics** are what the team can influence directly, such as task completion or time to complete.
- **Output metrics** are the business results, such as retention or revenue.
- **Guardrail metrics** make sure you don't harm something else, such as support volume or page speed.
- Record the baseline before building. Without it you can't show the change.
- Write the check date now. It makes follow-up a commitment.

### Proposed approach
- Give each function a few lines in its own words.
- Link to design files, but keep the summary readable without them.

### Trade-offs and decisions
This is the most valuable section for receipts. For every significant decision, record:

- **What we chose and why.**
- **What design gave:** a concession made to meet time, cost, or technical limits.
- **What design held firm on:** a quality or user need you would not trade away, and why.
- **What was left behind:** work deferred, with a note on when to revisit it.
- **Who agreed.**

Why this matters:
- It shows that compromise was deliberate, not accidental.
- It protects quality by stating what was non-negotiable and why.
- It helps later teams understand why the product works the way it does.

### Risks and open questions
- Name an owner and a next step for each item. Unowned risks stay risks.
- Review the list at every check-in and remove what is resolved.

### Rollout and measurement plan
- Phase the rollout when risk is high, so you can learn before everyone is affected.
- Include design QA and accessibility checks as explicit steps.
- Say who looks at the numbers and when.

### Outcome and follow-up
- Fill this in at the check date, even if the result is mixed. Honest results build trust.
- Credit the whole team. Name your own contribution clearly, and the contributions of others.

---

## Example trade-off entry (placeholders)

| Date | Decision | Options considered | Why we chose this | Design gave | Design held firm | Left behind (for now) | Agreed by |
| :--- | :------- | :----------------- | :---------------- | :---------- | :--------------- | :-------------------- | :-------- |
| {Date} | Ship {feature} in two phases | A. Full release. B. Two phases. C. Delay one quarter | Engineering needs {N} weeks for the full version, and the goal date is {date}. Phase one covers {X}% of use cases | Custom {element} replaced by the standard component in phase one | Keyboard and screen reader support in phase one, since it is required for {user group} | Bulk editing, to revisit after the first check on {date} | {Product, Engineering, Design} |

## Running the process

1. **Kick-off:** Product or design starts the document with sections 1 to 3. Share it before the first meeting.
2. **Async first:** Everyone adds comments and edits in the document before meeting. Use the meeting for the open points.
3. **Agree:** Mark the status as "Agreed" when contributors sign off on sections 2 to 6.
4. **Keep it alive:** Update trade-offs and risks as things change. Add the date to each change.
5. **Check in:** On the check date, fill in section 9 and decide on follow-up.
6. **Log receipts:** Copy your results, decisions, and credits into your [impact log](impact-log-and-receipts.md).

## Tips for plain-text collaboration
- Use short sentences and simple headings. Avoid jargon from one function that others won't know.
- Put the decision first and the reasoning after.
- Write disagreements down neutrally: "Engineering prefers A because {reason}. Design prefers B because {reason}."
- Date every entry. Don't delete old decisions. Mark them as superseded and link to the new one.
- Use a tool that keeps version history.
- Ask someone from a different function to read the document and say what is unclear.

## Common mistakes
- Writing the solution before the problem.
- Skipping baselines, then having no way to show improvement.
- Recording only what was built, not what was given up or deferred.
- Leaving the document unchanged after the kick-off.
- Treating the document as design's alone, or as product's alone.
- Hiding disagreement to keep the peace. It returns later and costs more.
- Filling in the outcome section only when it is positive.

## Follow-up
- Use this document as the source for entries in your [impact log](impact-log-and-receipts.md).
- Match the metrics to your team's goals using [OKR and SMART alignment](okr-and-smart-alignment.md).
- Review which level of scope your trade-offs show in [impact by level](impact-by-level.md).

## Related
- [Impact log and receipts](impact-log-and-receipts.md)
- [Impact by level](impact-by-level.md)
- [Manager guide: gathering context](manager-guide-gathering-context.md)
- [Individual development plan](individual-development-plan.md)
- [OKR and SMART alignment](okr-and-smart-alignment.md)

[← Back to Growth and Development](README.md) · [Main README](../README.md)
