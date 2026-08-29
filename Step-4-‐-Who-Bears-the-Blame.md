# Step 4 - Who Bears the Blame?

When an autonomous agent makes a serious mistake, the first question is:

> **Who is responsible?**

This is harder than in traditional software because responsibility is spread across:
- model providers
- product builders
- deployment teams
- users
- regulators
- the broader ecosystem

If nobody owns the problem clearly, accountability gets diluted.

---

## Is CEO Oversight Enough?

Sometimes organizations assume that executive sponsorship is enough.

It is not.

Why?

Because most CEOs are not AI specialists and may not fully understand:
- model risk
- system-level failure modes
- data and memory concerns
- compliance drift
- agent-to-agent interaction risks

### What works better
A cross-functional AI governance team with:
- technical experts
- legal and compliance
- product leadership
- ethics and policy
- operations and risk owners

Responsibility should be shared, clear, and structured.

---

## The Cricket Analogy

A useful way to understand shared responsibility is a cricket match.

```mermaid
flowchart TD
  A[Foundational Model Providers<br/>Bowler] --> B[AI Product Builders<br/>Batsman]
  B --> C[End Users<br/>Spectators]
  D[Broader Ecosystem<br/>Regulators / Auditors / Media / Civil Society] -.-> A
  D -.-> B
  D -.-> C
```

### The Bowler: Foundational Model Providers
Examples:
- OpenAI
- Anthropic
- Google
- Meta
- other foundation model companies

They build the base model.

### Their responsibility
They are responsible for:
- core model safety
- transparency
- interpretability where possible
- usage constraints
- responsible release practices
- ongoing model updates and risk management

But like a bowler, they cannot fully control what happens after the ball is in play.

---

### The Batsman: AI Product Builders
These are the companies that turn models into products.

Examples:
- a travel-booking agent
- a customer support assistant
- a research assistant product

They decide how the model is used.

### Their responsibility
They are usually responsible for:
- product-level safety layers
- user experience
- monitoring
- moderation
- compliance
- deployment controls
- user protection

In many cases, product builders carry **primary operational responsibility** for the user-facing system.

---

### The Spectators: End Users
Users are not passive anymore.

They are part of the governance ecosystem.

### How users contribute
- reporting bad outputs
- asking for transparency
- refusing to over-trust the system
- demanding accountability
- shaping product improvement through feedback

Users are a safety layer, not just consumers.

---

### The Rest of the Stadium: The Broader Ecosystem
AI does not operate in a vacuum.

The wider ecosystem includes:
- regulators
- governments
- auditors
- researchers
- media
- civil society
- standards bodies

When AI systems fail, it is rarely one single failure.

It is usually a combination of gaps across the whole ecosystem.

---

## Governance Frameworks: Who Does What?

To avoid “someone else is handling it” situations, organizations use role frameworks.

### 1. RACI Framework

RACI maps accountability clearly.

| Letter | Meaning | Question It Answers |
|---|---|---|
| **R** | Responsible | Who does the work? |
| **A** | Accountable | Who is ultimately answerable? |
| **C** | Consulted | Who should provide input? |
| **I** | Informed | Who should be kept updated? |

### Why it helps
It prevents ambiguity about ownership.

---

### 2. DARE Framework

DARE is useful in fast-moving environments.

| Role | Meaning |
|---|---|
| **D** | Deciders |
| **A** | Advisors |
| **R** | Recommenders |
| **E** | Execution stakeholders |

### Why it helps
It speeds up safe decision-making by separating:
- who decides
- who advises
- who recommends
- who executes

---

## Standardized Documentation: The “Scorecards” of AI

Governance is impossible without documentation.

Documentation is not paperwork for paperwork’s sake.

It is how you prove:
- what you tested
- what you deployed
- what you restricted
- what you know about limitations
- how the system behaves

```mermaid
flowchart TD
  A[AI Documentation] --> B[Data Sheets<br/>Dataset provenance]
  A --> C[Model Cards<br/>Single model label]
  A --> D[System Cards<br/>Full system interactions]
  A --> E[AI Agent Index<br/>Safety details and red-teaming]
```

---

### 1. Data Sheets
Focus on the **data**.

They answer:
- where the data came from
- how it was collected
- what quality and fairness checks were done
- what legal constraints apply
- what limitations exist

---

### 2. Model Cards
Think of these like a **nutrition label for a model**.

They describe:
- intended use
- architecture
- training data
- evaluation results
- known limitations
- design choices

---

### 3. System Cards
These go beyond the single model.

They explain:
- how components interact
- what the full system does
- where safety and security controls live
- how accuracy and risk are managed

Why this matters:
> A model can be safe on paper, but the full system around it may still be dangerous.

---

### 4. AI Agent Index
A specialized type of documentation for agents.

It tracks things like:
- who can access the agent
- what usage controls exist
- what safety restrictions are in place
- what red-teaming or stress testing was performed

---

## Key Takeaway

Blame is not a single seat at the table.

It is a chain of responsibility.

The useful question is not:

> Who gets punished?

but:

> Who is responsible for preventing the failure in the first place?

And that requires:
- clear role assignment
- strong documentation
- cross-functional governance
- shared accountability across the ecosystem

---

## Next Step

Continue to: [Step 5 - The Road Ahead](Step%205%20-%20The%20Road%20Ahead)
