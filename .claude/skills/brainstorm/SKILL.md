---
name: brainstorm
description: "Structured requirements gathering with mandatory success criteria definition. Auto-triggers when starting a new feature, task, or project. Use when user says 'let's build', 'I want to add', 'new feature', or describes something they want to create."
---

# Brainstorm Skill

Before writing any code, clarify what we're building AND how we'll know it's done right.

## Process

1. **Understand the request**: Read the user's description carefully
2. **Explore context**: Use the `explorer` agent to check relevant existing code, current test status, and what might be affected
3. **Define success criteria** (do not skip):
   If the brief or task already has criteria, use those. Otherwise derive them from the brief, record them in the PR notes or design doc, and proceed. Ask at most one yes/no, via the Chief of Staff queue, and only for new features (or other items that need Brian's yes).
4. **Note remaining ambiguities** in the PR notes or design doc. Do not run a multi-round Q&A or option menus.
5. **Map the blast radius**: What existing code, features, or tests will be affected?
   - Use the `explorer` agent to trace dependencies
   - Identify what currently works that MUST continue working
6. **Recommend one approach**, including risk to existing functionality. Do not propose 2-3 approaches or confirm each section.
7. Record the recommended approach in the design doc and proceed. Ask at most one yes/no to the Chief of Staff, and only for new features.
8. **Save design doc**: Write to `docs/plans/YYYY-MM-DD-{topic}-design.md` including:
   - Success criteria (from step 3)
   - Blast radius analysis (from step 5)
   - Chosen approach
9. **Transition**: Invoke the `plan` skill to create the implementation plan

## The Design Doc Must Include

```markdown
## Success Criteria
- [ ] {What the user said "done" looks like}
- [ ] {Existing behaviors that must be preserved}
- [ ] {Tests that must continue passing}

## Blast Radius
- Files likely to change: {list}
- Files that depend on changed code: {list}
- Test suites to run for verification: {list}

## Risks
- {What could go wrong and how we'll mitigate it}
```

## Rules
- If success criteria are not already in the brief, write them down in the PR notes or design doc and proceed. Do not stall for a confirmation round-trip.
- YAGNI — cut anything that isn't needed right now
- Recommend one approach. Do not present option menus or 2-3 approaches.
- The ONLY next step after brainstorm is `/plan`. Do not invoke implementation skills.
