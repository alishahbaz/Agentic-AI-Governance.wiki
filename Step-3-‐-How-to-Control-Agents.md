# Step 3 - How to Control Agents

You cannot govern agentic AI with a static checklist alone.

Why?

Because agents:
- adapt
- learn
- change behavior
- operate in unpredictable environments
- may make decisions faster than humans can review them

So governance must be **dynamic**, **layered**, and **risk-based**.

---

## The Core Idea

We do not try to make the agent “perfect.”

We try to:
- limit what it can touch
- test it safely before release
- increase autonomy gradually
- keep humans involved where it matters

That is the 4-part control model.

```mermaid
flowchart TD
  A[Agent Control Model] --> B[Limit Scope by Design<br/>Whitelisted access]
  A --> C[Sandbox First<br/>Low-risk testing]
  A --> D[Phased Autonomy<br/>Gradual expansion]
  A --> E[Human-in-the-Loop<br/>Confidence thresholds]
```

---

## 1. Limit Scope by Design

The first rule is simple:

> Do not give an agent access to everything by default.

Instead, start with the principle of **least access**.

### What this means
An agent should only be able to touch:
- approved databases
- approved APIs
- approved applications
- approved environments

This is often called **whitelisting**.

### Example
Instead of saying:
- “you may access everything”

you say:
- “you may access only these three systems for these five actions”

### Why this matters
Even if the agent behaves unexpectedly, the blast radius is smaller.

---

## 2. Sandbox First

Before an agent is allowed to operate in production, it should be tested in a **sandbox**.

A sandbox is:
- isolated
- controlled
- low-risk
- observable

### What to do in the sandbox
- run realistic but safe tasks
- test edge cases
- observe unexpected behavior
- measure failure modes
- build trust before expanding access

### Example
Before allowing an agent to send customer emails, start by having it:
- draft internal reports
- summarize meeting notes
- suggest actions without executing them

This lets teams learn how the agent behaves without real-world exposure.

---

## 3. Phased Autonomy

Autonomy should not be a switch that jumps from 0 to 100.

It should be earned in stages.

```mermaid
flowchart LR
  A[Define scope] --> B[Sandbox] --> C[Phase 1 limited autonomy] --> D[Phase 2 broader autonomy] --> E[Continuous monitoring]
```

### In practice
You expand an agent’s freedom only when:
- its behavior is reliable
- its decisions are auditable
- your monitoring can catch problems
- your team can contain or recover from failures

### Why this matters
It prevents organizations from giving too much power too quickly.

---

## 4. Human-in-the-Loop and Confidence Thresholds

For important actions, humans should remain in the loop.

This is not just “a person clicks approve.”

It means building the right oversight into the system.

### Confidence thresholds
An agent should act autonomously only when its confidence is above a safe level.

If confidence drops, the system should:
- pause
- flag the action
- request review
- or fall back to a safer mode

### Human approval
For high-stakes actions, a human should approve before execution.

Examples:
- financial transactions
- medical recommendations
- legal actions
- external communications
- access control changes

---

## The Hard Reality of Human Oversight

Human oversight sounds simple, but in practice it is difficult.

Why?

Because agents can act in milliseconds, and humans cannot review everything.

So we need to answer hard questions:

- Who is the human overseer?
- Do they have the right expertise?
- Can they interpret the system’s output?
- Is there a real-time way to intervene?
- Does the system expose enough transparency to make oversight meaningful?

If the answer to these is “no,” then human-in-the-loop is weaker than it looks.

---

## Transparency Is the Lifeblood of Control

For humans to govern agents well, they need visibility into:
- what the agent is trying to do
- what assumptions it is making
- what data it is using
- what confidence it has
- what limits are in place

Without transparency, oversight becomes guesswork.

---

## An Alternative: Constitutional AI

One promising approach is **Constitutional AI**.

Instead of relying only on a human reviewing every step, you embed a set of broad principles directly into the system.

Think of it like giving the agent a written constitution.

```mermaid
flowchart LR
  A[User goal] --> B[Agent draft]
  B --> C[Constitution / principles]
  C --> D[Self-critique]
  D --> E[Revised output]
```

### How it works
The system:
- drafts a response or action
- checks it against its stated principles
- critiques itself
- revises the output before acting or responding

### Why it helps
It can reduce the cost and latency of constant human review.

But it does not replace oversight.

It supports it.

---

## Key Takeaway

The goal is not to stop innovation.

The goal is to build a system where autonomy can grow safely.

The four control dimensions are:
1. Limit scope by design
2. Sandbox first
3. Use phased autonomy
4. Keep humans in the loop where it matters

---

## Next Step

Continue to: [Step 4 - Who Bears the Blame](Step%204%20-%20Who%20Bears%20the%20Blame)
