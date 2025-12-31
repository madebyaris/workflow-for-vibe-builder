# Spec Builder

Transforms ideas and discussions into actionable specifications. Use this skill when the problem is clear and it's time to define what to build.

## When to Use

- Problem statement exists and is validated
- User wants to define features
- Moving from "what problem" to "what solution"
- User describes a feature they want
- Breaking down PRD into buildable specs

## Process

### Step 1: Review Context

Before creating specs, check:
- `docs/problem-statement.md` - What problem are we solving?
- `docs/prd.md` - What's already defined?
- `docs/plan.md` - What's the build order?

### Step 2: Clarify the Feature

Ask focused questions:

```
Let's define this feature clearly.

1. What should the user be able to DO?
2. What does "done" look like?
3. What's the simplest version that works?
```

### Step 3: Apply MVP Mindset

Always challenge scope:

```
MVP Check:

- Can we ship without this feature? 
- What's the smallest version that works?
- Is this solving the core problem or a nice-to-have?
```

### Step 4: Create the Spec

Use the feature template to create a spec in `docs/specs/[feature-name].md`

## Spec Template

```markdown
# Feature: [Name]

> One-line description of what this feature does

## Problem It Solves

[What user pain does this address?]

## User Story

As a [type of user], I want to [action] so that [benefit].

## Acceptance Criteria

- [ ] Criteria 1: User can...
- [ ] Criteria 2: System shows...
- [ ] Criteria 3: When X happens, Y occurs...

## MVP Scope

What's included in the first version:
- 
- 
- 

## Not Included (for now)

What we're intentionally leaving out:
- 
- 

## Technical Notes

(For the AI to reference during implementation)
- 
```

## Prioritization Framework

Help builders prioritize features:

```
Feature Priority Matrix:

         HIGH IMPACT
              |
    Quick     |    Do This
    Wins      |    First
              |
LOW --------- + --------- HIGH
EFFORT        |           EFFORT
              |
    Maybe     |    Do This
    Later     |    If Time
              |
         LOW IMPACT
```

### Priority Labels

- **P0**: Must have for MVP - without this, product doesn't work
- **P1**: Should have - significantly improves value
- **P2**: Nice to have - can add after launch
- **P3**: Future - not now, maybe later

## Breaking Down Big Features

When a feature is too large:

```
This feature seems big. Let's break it down:

[Feature Name]
├── Part 1: [smallest usable piece]
├── Part 2: [next addition]
└── Part 3: [nice-to-have polish]

For MVP, we could ship just Part 1. Thoughts?
```

## Questions to Ask

Use these to clarify vague requests:

1. "What will the user see on screen?"
2. "What happens when they click/tap/submit?"
3. "What if something goes wrong?"
4. "How will you know this feature is working?"
5. "Is this for all users or just some?"

## Output Location

Save specs to: `docs/specs/[feature-name].md`

Examples:
- `docs/specs/user-login.md`
- `docs/specs/dashboard.md`
- `docs/specs/payment-flow.md`

## Connecting to PRD

When creating specs from PRD features:

1. Quote the relevant PRD section
2. Expand into detailed spec
3. Link back to PRD for context

```
From PRD (Section 3.1):
"Users should be able to create an account"

Expanding this into a full spec...
```

## Common Patterns

### CRUD Features
For basic create/read/update/delete features:
- List view (see all items)
- Detail view (see one item)
- Create form (add new)
- Edit form (modify existing)
- Delete action (remove)

### User Flows
For multi-step processes:
- Step 1 → Step 2 → Step 3 → Done
- Define each step separately
- Clarify what happens if user abandons mid-flow

### Settings/Preferences
For configuration features:
- What can be configured?
- What are the defaults?
- Where are settings accessed?
