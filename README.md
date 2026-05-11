# Hobbit

A decomposition framework. Any complex task, broken to its smallest units — solved simply, elegantly, efficiently.

## What it is

Hobbit breaks any goal down into a full hierarchical tree — from high-level objective to atomic, executable leaves. Every node has a clear expected output. Every dependency is explicit. Nothing is hidden.

## How it works

You describe a goal. Hobbit produces a markdown tree where:
- **Composite nodes** contain sub-nodes (further decomposition needed)
- **Atomic nodes** can be executed in one step with clean success/failure
- **Dependencies** link nodes in execution order
- **Expected output** defines what success looks like

## Structure

```
<goal>/
├── hobbit-trees/
│   └── <goal-name>.md     ← the decomposition tree
└── skills/
    └── hobbit/           ← agent skill
        └── SKILL.md
```

## Example Tree

See `hobbit-trees/personal-website.md` for a full sample decomposition of building a personal website — from planning to deployment, every node detailed.

## For Agents

Invoke `hobbit` when:
- The user asks to "break this down", "decompose this", or "plan this out"
- A complex task needs full structural clarity before action
- You need to hand a decomposed task to another agent or team

## Build your own

1. Describe the goal clearly
2. Decompose to atomic leaves (each one executable in one step, clean fail/success)
3. Identify all dependencies between nodes
4. Define expected output for every node
5. Execute, track status, revise as needed

> _Complex things are just simple things stacked elegantly._

---

*Built by [rishi-ie](https://github.com/rishi-ie) | Part of the rishi-ie portfolio*