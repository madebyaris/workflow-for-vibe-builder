# /plan - Start Planning Phase

Start or revisit the planning phase for your project.

## What This Command Does

1. Checks current project status
2. Reviews or creates PRD
3. Defines MVP scope
4. Creates a build plan

## When to Use

- Starting a new project
- Pivoting to a new direction
- Adding a major new feature
- Revisiting scope after feedback

## Instructions

When the user runs this command:

### Detect Input Mode

**Mode A: User provides an idea**
If user says something like:
- `/plan I want to build a parking spot app`
- `/plan Create an app for tracking habits`
- `/plan Build a tool for freelancers to send invoices`

→ Use their idea to **directly fill in** the PRD and plan. Don't ask many questions - make reasonable assumptions based on the idea and fill the documents.

**Mode B: Just `/plan` with no idea**
→ Ask questions interactively to discover what they want to build.

---

## Mode A: Idea Provided - Direct Fill

When user provides an idea with the command:

### Step 1: Acknowledge and Analyze

```
Got it! You want to build: [restate their idea]

Let me create your PRD and build plan based on this...
```

### Step 2: Fill PRD Directly

Create `docs/prd.md` with reasonable assumptions:

```markdown
# Product Requirements Document

**Status:** Draft
**Last Updated:** [today]

## 1. Problem Statement

[Infer the problem from their idea]
Example: "People waste time driving around looking for parking spots"

## 2. Target User

[Infer who would use this]
Example: "Drivers in busy urban areas who need to find parking quickly"

## 3. Our Solution

[Restate their idea as a solution]
Example: "A mobile app that shows real-time parking availability nearby"

## 4. MVP Features

| Feature | Description | Priority |
|---------|-------------|----------|
| [Feature 1] | [Description] | P0 |
| [Feature 2] | [Description] | P0 |
| [Feature 3] | [Description] | P0 |

## 5. Out of Scope

- [Things not in MVP]
- [Future features]

## 6. Success Metrics

| Metric | Target |
|--------|--------|
| [Metric] | [Target] |

## Approval

- [ ] PRD complete and approved
```

### Step 3: Fill Plan Directly

Create `docs/plan.md`:

```markdown
# Build Plan

**Created:** [today]
**Status:** Draft
**Target MVP Date:** [reasonable estimate]

## The Problem

[From PRD]

## The Solution

[From PRD]

## MVP Scope

### Must Have
- [ ] [Feature 1]
- [ ] [Feature 2]
- [ ] [Feature 3]

### Not Now
- [Future feature 1]
- [Future feature 2]

## Build Order

| Step | What We Build | Est. Time | Status |
|------|---------------|-----------|--------|
| 1    | [First thing] | [time]    | [ ]    |
| 2    | [Second thing]| [time]    | [ ]    |
| 3    | [Third thing] | [time]    | [ ]    |

## Ready?

- [ ] Plan approved
```

### Step 4: Update Active Context

Update `docs/activeContext.md` with:
- Phase: Planning
- Current focus: Reviewing PRD and Plan
- What we're building: [their idea]

### Step 5: Present for Review

```
Done! I've created your PRD and build plan.

📋 **PRD Summary:**
- Problem: [one line]
- Solution: [one line]
- Target User: [one line]

🗺️ **Build Plan:**
1. [Step 1]
2. [Step 2]
3. [Step 3]

Estimated MVP time: [X]

Please review:
- `docs/prd.md` - Your product requirements
- `docs/plan.md` - Your build plan

What would you like to do?

A) Looks good! Approve and start building
B) I want to change the PRD
C) I want to change the plan
D) Let me add more details about my idea
```

---

## Mode B: No Idea - Interactive Discovery

When user just says `/plan` without an idea:

### Step 1: Check Current State

```
Starting Plan Mode...

Let me check where we are:
- [ ] Checking docs/activeContext.md
- [ ] Checking docs/prd.md
- [ ] Checking docs/plan.md
```

Report findings:
- If first time: "Looks like a fresh start!"
- If existing: "Found existing project. Current status: [X]"

### Step 2: Problem Discovery

If no PRD exists:
```
Let's start with the basics.

What problem are you trying to solve?
(Tell me about a frustration you or others have)
```

If PRD exists but needs updating:
```
I see your existing PRD. Want to:

A) Keep it and continue planning
B) Update some sections
C) Start fresh with a new direction
```

### Step 3: Define MVP Scope

Guide through scope definition:
```
Now let's decide what's in the first version.

Remember: "Do MVP, deploy to market, see how it goes!"

What's the MINIMUM needed to test if this idea works?
```

### Step 4: Create Build Plan

After scope is defined, create `docs/plan.md`:
```
Let me create your build plan...

This is the order we'll build things:
1. [First thing]
2. [Second thing]
3. [Third thing]

Estimated time to MVP: [X]

Does this look right?
```

### Step 5: Get Approval

```
Plan Summary:

Problem: [one sentence]
Solution: [one sentence]
MVP Features: [list]
Build Order: [numbered list]

Ready to approve this plan?

A) Yes, let's build! (Switch to Agent Mode)
B) I want to change something
```

---

## Output Files

This command creates/updates:
- `docs/prd.md` - The product requirements
- `docs/plan.md` - The build plan
- `docs/activeContext.md` - Updated with planning status

## Making Assumptions

When filling documents directly (Mode A), make reasonable assumptions:

### Good Assumptions
- Standard MVP features for the app type
- Common target users for the problem space
- Typical success metrics (users, engagement, etc.)
- Reasonable build order (setup → core feature → polish)

### Flag Uncertainties
If something is unclear, note it:
```
Note: I assumed [X]. Let me know if you meant something different.
```

### Keep It Small
Always lean toward SMALLER scope:
- 3-5 MVP features max
- 3-5 build steps max
- Shortest reasonable timeline

## Completion

When plan is approved:
```
Plan approved and saved!

Next step: Switch to Agent Mode and say:
"Let's start building Step 1"

Or use the /build command to begin.
```
