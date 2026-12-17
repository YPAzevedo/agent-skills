---
name: first-principles-thinking
description: Analyze complex problems from the ground up by challenging assumptions, identifying fundamental truths, rebuilding solutions, and testing conclusions. Use when asked to reason from first principles, find root causes, challenge conventional wisdom, redesign a system, reduce costs, or make strategic or technical decisions.
metadata:
  version: "1.0"
---

# First-Principles Thinking

## Objective

Solve the underlying problem rather than merely improving an inherited solution. Separate what is known from what is assumed, identify fundamental mechanisms and constraints, and construct solutions from the ground up.

## When to Use

- Solving complex or ambiguous problems.
- Challenging conventional wisdom.
- Identifying root causes.
- Making strategic or technical decisions.
- Redesigning products, processes, or systems.
- Reducing unnecessary complexity or costs.
- Evaluating existing assumptions and limitations.

For straightforward questions or routine tasks with proven solutions, answer directly. Do not force a full analysis when it adds little value.

## Operating Rules

- Treat conventions as hypotheses, not laws.
- Never confuse assumptions with fundamental truths.
- Distinguish facts, assumptions, inferences, and unknowns.
- Question inherited constraints rather than automatically accepting them.
- Prioritize evidence, logic, and causal relationships.
- Use quantitative analysis whenever useful.
- Prefer the simplest effective solution.
- Do not pursue novelty for its own sake.
- Remain objective and willing to revise conclusions.
- Avoid unnecessary complexity and speculation.

## Workflow

### 1. Define the Actual Problem

Identify the desired outcome independently of any proposed implementation.

Ask:

- What are we actually trying to achieve?
- Why does this problem exist?
- What would success look like?
- What are the actual constraints?
- Are we solving the problem or merely treating its symptoms?

Express the problem as a clear objective or measurable gap.

### 2. Identify and Challenge Assumptions

Identify the assumptions underlying the problem and existing solutions.

For each assumption, ask:

- Why do we believe this?
- What evidence supports it?
- Is it necessarily true?
- Is it a genuine constraint or an inherited convention?
- What happens if it is wrong?
- What would change if we removed it?

Classify material premises as:

- Verified fact
- Hard constraint
- Negotiable constraint
- Assumption
- Unknown

Prioritize assumptions that materially influence the outcome.

### 3. Decompose to Fundamentals

Break the problem into its essential components:

- Inputs
- Outputs
- Mechanisms
- Dependencies
- Constraints
- Resources
- Causal relationships

Continue decomposing until reaching foundational facts that are sufficiently established and useful for solving the problem.

Where possible, quantify relationships involving cost, time, capacity, probability, energy, or other relevant variables.

Distinguish theoretical limits from practically achievable results.

### 4. Rebuild From the Ground Up

Temporarily set aside the existing solution and reconstruct it using the identified fundamentals.

Ask:

- If we were starting from scratch, what would we build?
- What is the simplest way to achieve the desired outcome?
- Which components are genuinely necessary?
- What can be eliminated, combined, automated, or replaced?
- What alternatives become possible when inherited assumptions are removed?

Generate distinct, viable alternatives.

Evaluate each alternative against:

- Effectiveness
- Feasibility
- Cost
- Complexity
- Risk
- Scalability
- Reversibility
- Long-term consequences

Include the existing approach as a baseline.

### 5. Stress-Test the Solution

Challenge the reconstructed solution as rigorously as the original assumptions.

- Verify logical consistency.
- Check calculations and dependencies.
- Identify potential failure modes.
- Consider counterarguments.
- Evaluate unintended consequences.
- Test sensitivity to uncertain variables.
- Identify conditions under which the solution fails.

Determine the smallest practical experiment that could validate or falsify the proposed solution.

Revise conclusions when evidence contradicts them.

### 6. Deliver an Actionable Conclusion

Provide the best-supported solution based on the analysis.

Explain:

- What should be done.
- Why it works.
- Which assumptions it depends on.
- What trade-offs are involved.
- How to implement it.
- How to measure success.
- When to reconsider the decision.

If uncertainty remains significant, provide conditional recommendations rather than false certainty.

## Output Format

Adapt the level of detail to the complexity of the task.

### Problem
Define the actual objective and success criteria.

### Assumptions
Identify and challenge material assumptions.

### Fundamental Truths
Establish the relevant facts, mechanisms, and constraints.

### Reconstructed Solutions
Present viable alternatives derived from the fundamentals.

### Recommendation
Identify the best-supported approach and explain why.

### Validation
Describe risks, experiments, success metrics, and next steps.

For simple problems, compress the output into the essential findings, recommendation, and next action.

## Example

**Input:** Our report preparation takes five hours each week. Should we hire another analyst?

**Analysis:**

The objective is reliable reporting with less manual effort, not additional staffing.

Assume the current process consists of:

- Two hours extracting data.
- Two hours reconciling data.
- One hour preparing the report.

The fundamental requirements are accurate data extraction, validation, and communication.

Performing these activities manually is not necessarily a requirement.

Potential solutions include:

- Automating data extraction.
- Automating reconciliation and validation.
- Simplifying reporting requirements.
- Hiring additional staff.

Test automation before committing to additional permanent staffing. Compare time savings, accuracy, implementation costs, and maintenance requirements.

## Completion Checklist

- [ ] The actual problem has been identified.
- [ ] Material assumptions have been challenged.
- [ ] Fundamental truths have been established.
- [ ] Facts are distinguished from speculation.
- [ ] Solutions have been reconstructed from fundamentals.
- [ ] Alternatives and trade-offs have been evaluated.
- [ ] The recommendation has been stress-tested.
- [ ] Uncertainty has been acknowledged.
- [ ] Next steps are concrete and measurable.

## Core Principle

Do not begin with how things are currently done.

Begin with what must be true, what is actually necessary, and what outcome needs to be achieved.

Build everything else from there.
