# Impact Log and Receipts

## When to use
- Continuously. Add entries weekly or after any meaningful milestone.
- Before a 1:1, review cycle, promotion discussion, or planning session.
- When you need to explain how design work connected to a business result.

## When not to use
- As a way to compare people against each other.
- To claim credit for team results. Show your contribution and credit the others.
- Filled in by the manager alone. The person owns their log.

## Goal
Build a running record of your work, your decisions, and your evidence so you can show your value without scrambling at review time.

## Principle
"Receipts" means evidence. A good receipt answers four questions: what did you do, why did it matter, what changed, and how do we know? This idea is often called a brag document, popularized by Julia Evans.

## What counts as a receipt

| Type | Examples |
| :--- | :------- |
| Metric | Task completion, time on task, conversion, adoption, retention, support tickets, error rates, NPS or CSAT |
| Research | Usability findings, before-and-after test results, interview quotes, survey results |
| Artifact | Design file, prototype, decision record, product document, recording, screenshot |
| Quality | Accessibility audit results, design-system component usage, bug counts, design QA notes |
| People | Mentoring you gave, feedback you received, a process you improved, a teammate you unblocked |
| Decision | A trade-off you documented, a scope you negotiated, a direction you changed |

## Entry template

| Date | What I did | Why it mattered | Impact (metric or outcome) | Evidence | Skills shown |
| :--- | :--------- | :-------------- | :------------------------- | :------- | :----------- |
| | | | | | |

### How to fill each column
- **Date:** When it happened or shipped.
- **What I did:** Your action, in first person. Name collaborators.
- **Why it mattered:** The problem, risk, or goal it addressed. Link it to a team or company goal.
- **Impact:** A metric or an outcome. If it is not measured yet, write "not yet measured" and note when you'll check.
- **Evidence:** A link, screenshot, quote, or document.
- **Skills shown:** The skills it required. Be specific.

## The logging habit
- Spend 10 minutes at the end of each week.
- Write entries as they happen. Memory fades quickly.
- Log small things too: a decision, a bug you caught, a person you helped.
- Mark open items "check impact on {date}." Come back and close the loop. This is where compounding starts.

## Connecting design work to a metric or initiative

Most design work is judged by its link to a goal. Build the chain explicitly so you don't have to reconstruct it later.

```text
Company goal
  -> North Star metric
    -> Input metrics (the levers that move it)
      -> Initiative or feature
        -> What design changed
          -> Evidence it worked
```

### Illustrative example (all values are placeholders, use your real data)

| Link in the chain | Example |
| :---------------- | :------ |
| Company goal | Grow the number of teams who rely on the product every week |
| North Star metric | Weekly active teams that complete a shared task |
| Input metrics | New-user activation, invite acceptance, time to first shared task |
| Initiative | Redesign onboarding and the invite flow |
| What design changed | Cut the setup from {N} steps to {M}, rewrote invite copy, added a first-task template |
| Evidence | Activation {baseline}% to {new}%, usability test completion {X}/{Y}, support tickets about setup {before} to {after} |

How to say this in an entry:

> Redesigned the invite and first-task flow with product and engineering to raise new-team activation, an input to our North Star of weekly active teams. Activation moved from {baseline} to {new} over {period}. Usability test: {X} of {Y} participants completed the first shared task unaided. Link: {file or report}.

### Compounding the impact
A single result is a snapshot. Compounding shows the work kept paying off.

1. **Baseline.** Record the metric before you change anything.
2. **Launch result.** Record the first change, and note how long you waited to measure it.
3. **Iteration.** Log each follow-up: what you learned, what you adjusted, what moved.
4. **Maintenance.** Log what you did to keep the gains: design-system updates, content fixes, accessibility fixes, tuning for edge cases.
5. **Reuse.** Log where others adopted the pattern, such as another team using the component.

## Impact across the rollout lifecycle

UX effort doesn't stop at launch. Here is what to log at each stage.

| Phase | What design typically does | What to log as a receipt |
| :---- | :------------------------- | :----------------------- |
| Discovery | Research, problem framing, defining success metrics with product | Insights that changed scope, the metric you helped define, the baseline |
| Design | Concepts, testing, trade-off decisions | Test results, options you rejected and why, decisions with their rationale |
| Build | Specs, design QA, pairing with engineering, adjusting for constraints | Bugs caught before release, compromises made, components added to the system |
| Rollout | Phased release, feature flags, in-app guidance, support content | Rollout plan, cohort results, issues found early and fixed |
| Tune and maintain | Reading metrics and feedback, small refinements, accessibility and consistency fixes | Before-and-after of each refinement, regressions prevented, patterns reused |

## What it means for the business, with and without UX effort

Describe this honestly. You usually can't prove what would have happened without the work, so use comparisons you can support: a prior release, a control group, a usability test of the old versus new design, or support data.

| Area | Without dedicated UX effort | With dedicated UX effort | How to make it concrete |
| :--- | :-------------------------- | :----------------------- | :---------------------- |
| Problem definition | Teams build what was asked, not always what was needed | The problem is validated before building | Note a scope change research caused |
| Adoption | Features ship but users don't find or understand them | Users reach value faster | Activation or feature-adoption rate |
| Rework | Issues surface after release and cost more to fix | Issues are found in testing | Count of issues found pre-launch versus post-launch |
| Support load | More confusion and tickets | Fewer avoidable questions | Ticket volume on the topic, before and after |
| Consistency | Each team solves the same problem differently | Shared patterns speed up delivery | Number of components reused |
| Risk | Accessibility and trust issues reach customers | They are caught early | Audit results, resolved issues |

## Telling the story: STAR plus Reflection

- **Situation:** the context and the problem
- **Task:** what you were responsible for
- **Action:** what you did, including decisions and trade-offs
- **Result:** the measurable outcome
- **Reflection:** what you learned and what you would change

### Plain-text example (placeholders to replace)

```text
Result first: Activation for new teams rose from {baseline} to {new} in {period}.

Situation: New teams were dropping off during setup. Product wanted to raise activation, an input to our North Star of weekly active teams.

Task: I led design for the onboarding and invite flow, working with the product manager, two engineers, and a researcher.

Action: I ran {N} interviews and reviewed session recordings to find the drop-off points. I proposed cutting setup to {M} steps. Engineering flagged that one step depended on a legacy service, so we agreed to keep it in the first release and remove it in the next. I tested two versions of the invite copy with {N} participants and shipped the clearer one. I documented the decision in the product doc.

Result: Activation {baseline} to {new}. Support tickets about setup moved from {before} to {after}. {X} of {Y} test participants completed the first task unaided.

Reflection: I should have set the baseline earlier. Next time I'll agree on the success metric during discovery, and plan the legacy-service cleanup in the roadmap rather than leaving it as follow-up.

Evidence: {link to doc, test report, dashboard}.
```

## Receipts by level (snapshot)

The same log works at every level. What changes is the scope of the impact and what you are expected to show. Full detail is in [impact by level](impact-by-level.md).

| Level | Primary lens | Typical receipts |
| :---- | :----------- | :--------------- |
| Designer | Craft quality and reliable implementation | Well-executed flows, tested designs, clean specs, design QA, bugs caught, accurate handoff |
| Senior designer | Craft plus ownership of a problem area | Outcomes on an initiative, trade-offs documented, mentoring, influence on the roadmap for the area |
| Principal designer | Craft, plus direction across teams | Strategy that shaped multiple teams, systems and patterns others adopted, decisions that changed company direction |
| Design manager | Team capability and outcomes | Team outcomes, growth of people, hiring, process improvements, clarity of priorities, quality of the work across the team |

## Principles for showcasing

- Lead with the outcome, then explain the work.
- Use numbers where honest ones exist, such as time saved, adoption, satisfaction, or errors reduced. Never invent them.
- Say "not yet measured" when it's true, and schedule a time to check.
- Credit collaborators. Show your contribution without erasing the team.
- Link to the artifact: a screenshot, document, or recording.
- Add a line linking the work to a team or company goal.
- Show the trade-offs, including what you chose not to do and why.

## Often undervalued work to log

- Mentoring and feedback you gave.
- Process improvements, templates, and documentation.
- Unblocking others and resolving cross-team disagreements.
- Accessibility and quality work that prevents problems.
- Maintenance and tuning after launch.
- Decisions to cut scope, with the reasoning.

## For managers

- Encourage the habit. Ask "What's in your log this month?" in the 1:1.
- Review it together and help the person name impact they undervalue.
- Ask follow-up questions: "How do you know?" "Who else was involved?" "What would you do differently?"
- Check for balance: results, craft, people, and process work.
- Help people link the work to team and company goals, then to the review criteria for their level.
- Never use the log as a surveillance tool. The person decides what to share.

## Common mistakes

- Logging activities ("redesigned the page") with no outcome.
- Inventing or rounding up numbers.
- Claiming team results as personal results.
- Waiting for review time to write it all down.
- Never going back to measure the impact.
- Leaving out trade-offs and the things you chose not to do.

## Follow-up

- Review your log monthly and pull the strongest entries into your [journey map](skills-and-journey-mapping.md).
- Use patterns in your receipts to update your [individual development plan](individual-development-plan.md).
- Align entries to team goals using [OKR and SMART alignment](okr-and-smart-alignment.md).

## Related
- [Manager guide: gathering context](manager-guide-gathering-context.md)
- [Skills and journey mapping](skills-and-journey-mapping.md)
- [Impact by level](impact-by-level.md)
- [Co-writing product docs](co-writing-product-docs.md)
- [Monthly 3-1 log](monthly-3-1-log.md)

[← Back to Growth and Development](README.md) · [Main README](../README.md)
