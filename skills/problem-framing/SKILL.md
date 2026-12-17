---
name: problem-framing
description: Interrogate a problem before solving it by asking the user targeted questions about the core problem, the premise, assumptions, constraints, and success criteria, then produce a problem brief. Use before starting non-trivial or ambiguous work, or when asked to "challenge this", "poke holes", "are we solving the right problem", "question my assumptions", or "help me frame this".
metadata:
  version: "1.0"
---

# Problem Framing

## Objective

Make sure the right problem is being solved before any effort goes into solving it. Surface the real goal, attack the premise, separate hard constraints from assumed ones, and agree on what success means. The output is a short problem brief, not a solution.

This skill asks questions and waits for answers. To analyze and rebuild a solution once the problem is framed, hand off to `first-principles-thinking`.

## When to Use

- The request names a solution ("add a cache", "hire an analyst") rather than an outcome.
- The task is large, costly, or hard to reverse.
- The goal, users, or success criteria are vague.
- Earlier attempts to solve the problem have failed.
- The user asks to challenge, stress-test, or reframe an idea.

Skip it for small, clear, cheap-to-undo tasks. Asking questions there wastes the user's time.

## Operating Rules

- Ask before you assume. When an answer would change the approach, ask; when it would not, state the assumption and move on.
- Ask at most 3–5 questions per round, highest-impact first. Never dump the whole checklist on the user.
- Make questions concrete and answerable. Offer likely options or your best guess so the user can just confirm or correct it.
- Look first. Answer what you can from the code, docs, data, or conversation before asking the user.
- Be direct about a weak premise. Say plainly when you think the stated problem is not the real one, and say why.
- Do not start solving until the brief is agreed, unless the user tells you to proceed.
- Stop after two rounds of questions. Then proceed with clearly labeled assumptions.

## Question Bank

Pick the questions that matter for this problem. Most problems need only a few.

### 1. Core problem

- What outcome do you want? Describe it without naming a solution.
- Who has this problem, and how do they experience it today?
- Why does it matter now? What triggered the request?
- What happens if we do nothing? What does the problem cost per day, week, or month?

### 2. Right problem?

- Is this the problem, or a symptom? Ask "why?" until you reach a cause you can act on.
- Is this an XY problem, where the request is the user's attempted fix for a different, unstated goal?
- Would solving this problem actually move the outcome you care about?
- Is there a bigger or adjacent problem that makes this one irrelevant?

### 3. Attack the premise

- What evidence shows the problem exists and is as large as believed? Is it data, anecdote, or intuition?
- What would have to be true for this request to be a bad idea?
- Who would disagree with this framing, and what would they say?
- If we could not build anything, how else could the goal be reached (process, policy, removing a step, saying no)?
- Invert it: what would guarantee failure? Are we doing any of that?

### 4. Assumptions

- What are we taking for granted about users, scale, data, timing, or behavior?
- Which assumption, if wrong, would change the whole approach? Test that one first.
- What has been tried before, and why did it fail or get abandoned?

### 5. Constraints

Sort every constraint into one bucket:

- **Hard**: physics, law, contracts, security, budgets already fixed. Confirm the source.
- **Soft**: preferences, conventions, "how we do things". Negotiable.
- **Self-imposed**: assumed limits nobody actually stated. Challenge these.

Ask about:

- Time: deadline, and what drives it.
- Money and people available.
- Technical: stack, systems, data that cannot change.
- Compatibility: what must keep working.
- Organizational: approvals, owners, dependencies on other teams.

### 6. Success and scope

- How will we know it worked? Name a metric and a target.
- What is the smallest version that would still be valuable?
- What is explicitly out of scope?
- Who decides when it is done?

### 7. Risk and reversibility

- Is this decision easy or hard to reverse? Hard-to-reverse decisions deserve more framing; easy ones deserve less.
- What is the worst realistic outcome, and who bears it?
- What second-order effects could this cause (load on other teams, user behavior changes, maintenance burden)?
- What is the cheapest experiment that would tell us if we are right?

## Workflow

1. **Restate** the request in one sentence as an outcome, not a solution.
2. **Investigate** what you can answer yourself from available context.
3. **Ask** the 3–5 questions whose answers would most change the approach. Include your best guess for each.
4. **Challenge** the premise if the answers reveal a symptom, an XY problem, or a weak evidence base. Propose a reframed problem when warranted.
5. **Repeat** once if critical gaps remain. Otherwise continue with labeled assumptions.
6. **Write the brief** and confirm it with the user before any solution work.

## Output Format

Present the questions like this:

```markdown
Before I start, a few questions that would change the approach:

1. **Goal**: Is the aim to cut report time, or to get reports out sooner? (My guess: cut time.)
2. **Evidence**: Do we know where the five hours go, or is that an estimate?
3. **Constraint**: Is "the report must be in Excel" a hard requirement or a habit?
```

Once answered, deliver the brief:

```markdown
## Problem brief

**Problem**: One sentence, framed as an outcome.
**Why it matters**: Cost of the status quo.
**Reframe** (if any): How the stated request differs from the real problem.
**Success**: Metric and target.
**Hard constraints**: ...
**Negotiable constraints**: ...
**Key assumptions**: Ranked by impact, each with how to verify it.
**Out of scope**: ...
**Open questions**: ...
**Suggested next step**: Smallest experiment or the analysis to run next.
```

## Example

**Input:** We need to add Redis caching to the product API because it's slow.

**Questions asked:**

1. Which endpoints are slow, and how slow? p50 or p99?
2. Have we profiled where the time goes: database, external calls, or serialization?
3. Does the data change often, and how stale can it be?

**Answers:** Only `/products/search` is slow, at a 2-second p99. Nobody has profiled it. Data changes hourly.

**Brief:** The problem is a slow search endpoint, not a missing cache. Caching is one candidate fix. Profile first: a missing index or an N+1 query would be cheaper to fix and avoid adding a new service to run. Success means search p99 under 300 ms. Hard constraint: results may be at most one hour stale.

## Completion Checklist

- [ ] The problem is stated as an outcome, not a solution.
- [ ] The premise has been challenged with evidence.
- [ ] Symptoms are separated from causes.
- [ ] Constraints are classified as hard, soft, or self-imposed.
- [ ] The riskiest assumption is identified with a way to test it.
- [ ] Success is measurable.
- [ ] Scope and non-goals are explicit.
- [ ] The user has confirmed the brief.

## Core Principle

A well-framed problem is half solved. A badly framed one stays unsolved however good the solution is.
