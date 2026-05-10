# Hobbit

A decomposition framework. Any complex task, broken to its smallest units — solved simply, elegantly, efficiently.

When you need to achieve a final goal, hobbit decomposes it completely until you have full clarity: every step, every dependency, every atomic action — nothing hidden.

---

## When to Use

Use `hobbit` when:
- You have a **complex goal** and no clear path to it
- You want **full visibility** of everything between here and the goal
- You're planning a project, a system, a launch — anything that needs structural clarity
- You want to hand a task to an agent and know it can't miss anything
- You want to **understand a domain** by breaking it into its constituent parts

---

## What It Produces

A **markdown tree** — a hierarchical decomposition from goal to atomic leaves.

The tree is human-readable and editable. The agent can work with it directly. Users can revise it. It's just markdown — no special tooling needed.

---

## Tree Structure

```markdown
# HOBBIT: <Goal Name>

**Goal**: <One-sentence description of the final goal>
**Created**: <YYYY-MM-DD>
**Status**: draft | in-progress | complete

---

## [<ID>] <Node Name>

**Type**: atomic | composite
**Expected output**: <What success looks like for this node>
**Dependencies**: <IDs of nodes that must complete before this one, or "none">
**Timeout**: <Optional: estimated time (e.g., "10 minutes", "2 hours")>
**Status**: pending | in-progress | complete | blocked

**Description**:
<What this node does. Why it matters. What it contributes to the parent goal.>

**If atomic** (can execute directly):
**Execution**:
<The exact action, command, or API call needed. Be specific enough that an agent can run this without further decomposition.>

**If composite** (contains sub-nodes):
**Sub-nodes**: [A], [B], [C]
```

### Example: Top Levels of "Launch a SaaS Product"

```markdown
# HOBBIT: Launch a SaaS Product

**Goal**: Ship a working SaaS product with paying customers within 90 days
**Created**: 2026-05-10
**Status**: in-progress

---

## [1] Product Definition

**Type**: composite
**Expected output**: A clear product spec that defines what we're building, for whom, and why
**Dependencies**: none
**Status**: complete

**Description**:
Define the product before building anything. Know who the customer is, what pain point we're solving, and what the core experience looks like.

**Sub-nodes**: [1.1], [1.2], [1.3]

---

## [1.1] Identify Target Customer

**Type**: atomic
**Expected output**: A written description of the ideal customer persona including their role, industry, pain point, and current alternatives
**Dependencies**: none
**Status**: complete

**Description**:
We need to know exactly who we're building for before writing a single line of code.

**Execution**:
Conduct customer interviews (minimum 5) or analyze existing data about similar products. Document findings in customer-persona.md.

---

## [1.2] Define Core Value Proposition

**Type**: atomic
**Expected output**: A one-sentence value proposition that clearly states what we do, for whom, and the primary benefit
**Dependencies**: [1.1]
**Status**: complete

**Description**:
The value prop is the anchor for every other decision. If we can't write it clearly, we don't understand the product yet.

**Execution**:
Using the customer persona from [1.1], write 3 variations of the value proposition. Select the clearest one. Document in value-proposition.md.

---

## [1.3] Design Core Feature Set

**Type**: composite
**Expected output**: A prioritized list of features (max 5 for MVP) with acceptance criteria for each
**Dependencies**: [1.2]
**Status**: complete

**Sub-nodes**: [1.3.1], [1.3.2], [1.3.3]

---

## [1.3.1] Feature: Authentication

**Type**: atomic
**Expected output**: Users can sign up, log in, and log out. Password reset functional. No auth-related bugs in the MVP.
**Dependencies**: none
**Timeout**: 1 day
**Status**: complete

**Description**:
Every product needs identity. We use OAuth2 via Supabase.

**Execution**:
Implement Supabase Auth with email/password. Add protected route middleware. Write tests covering sign-up, login, logout, password reset.

---

## [2] Technical Architecture

**Type**: composite
**Expected output**: A technical spec covering stack, deployment, data model, and API design
**Dependencies**: [1]
**Status**: in-progress

**Sub-nodes**: [2.1], [2.2], [2.3], [2.4]

---

## [3] MVP Build

**Type**: composite
**Expected output**: A working version of the product that implements all [1.3] features and passes all acceptance tests
**Dependencies**: [2]
**Status**: pending

**Sub-nodes**: [3.1], [3.2], [3.3]

---

## [4] Launch

**Type**: composite
**Expected output**: Product is live, accessible to users, and first paying customer confirmed
**Dependencies**: [3]
**Status**: pending

**Sub-nodes**: [4.1], [4.2], [4.3]
```

---

## How to Use

### Decompose a Goal

1. **Identify the goal** — "I want to build X"
2. **Call hobbit** — `hobbit decompose <goal>` or just describe it naturally
3. **Hobbit outputs the full tree** — from goal to every atomic leaf
4. **User reviews and refines** — edit the markdown directly. Add nodes, change descriptions, adjust dependencies
5. **Execute or track** — work through the tree. Mark nodes complete. Let the status propagate

### Revise a Tree

Since it's just markdown, you can:
- Add a new node anywhere
- Split a node that turned out to be non-atomic
- Merge nodes that are too granular
- Add dependencies between nodes you didn't initially connect
- Change expected outputs as you learn more

### Execute a Tree

The tree itself doesn't execute — it's a map. But you can use it to:
- **Assign nodes to agents** by capability
- **Track progress** by updating node status
- **Find blocked work** — nodes with status "blocked" have unmet dependencies
- **Identify critical path** — the longest dependency chain from root to deepest leaf

---

## Skill Commands

| Command | Description |
|---------|-------------|
| `hobbit decompose <goal>` | Decompose a goal into a full hierarchical markdown tree |
| `hobbit update <node>` | Mark a node as in-progress, complete, or blocked |
| `hobbit split <node>` | Further decompose a composite node that turned out to be non-atomic |
| `hobbit merge <nodes>` | Merge multiple nodes into one |
| `hobbit status` | Show summary: total nodes, complete, in-progress, blocked |
| `hobbit find-blocked` | List all blocked nodes and why (unmet dependencies) |
| `hobbit critical-path` | Show the longest dependency chain from goal to leaf |
| `hobbit new <goal>` | Start a new hobbit tree for a goal |
| `hobbit show` | Display the current hobbit tree |

---

## Conventions

- **IDs use dot notation**: `[1]`, `[1.1]`, `[1.1.3]` — parent.child.grandchild
- **Atomic nodes have execution blocks** — composite nodes only have sub-nodes
- **Dependencies are ID references** — e.g., `[2.1], [2.3]`
- **Status propagates upward** — all sub-nodes complete = parent complete
- **Status propagates downward** — parent blocked = all sub-nodes blocked
- **All leaves are atomic** — if you find a non-atomic leaf, decompose it further
- **One goal per tree** — don't try to decompose multiple goals into one hobbit

---

## Notes for Agents

- When the user says "break this down", "decompose this", "plan this out" — invoke hobbit
- Start decomposition from the goal and work downward, not upward from available tools
- A node is **atomic** when an agent can execute it in one step with clean success/failure
- A node is **composite** when it requires multiple sub-steps to complete
- Always include the **expected output** for every node — without it, you can't determine failure
- Dependencies form a **DAG** — there should be no circular references
- After decomposition, ask: "Does this tree fully capture the path from here to the goal?"
- The user can edit the markdown directly — it's just a document
- When status changes, update the entire path: children update parent status
- `hobbit status` is useful after every work session to see what's blocked
