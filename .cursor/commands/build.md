# /build - Start Building a Feature

Start building the next feature or a specific feature from your plan.

## What This Command Does

1. Checks that a plan exists
2. Identifies the next feature to build
3. Reviews the spec (or creates one)
4. Guides step-by-step implementation

## When to Use

- Ready to start coding
- Moving to the next feature
- Resuming work after a break

## Instructions

When the user runs this command:

### Step 1: Verify Readiness

```
Build Mode Checklist:

- [ ] Plan exists (docs/plan.md)
- [ ] Plan is approved
- [ ] Current context loaded (docs/activeContext.md)
```

If plan is missing:
```
Hold on! I don't see an approved plan yet.

Let's create one first. Use /plan to start planning.
```

### Step 2: Identify What to Build

Check the plan for next uncompleted step:
```
According to the plan, next up is:

Step [X]: [Feature Name]
[Brief description]

Ready to build this?

A) Yes, let's go!
B) I want to skip to a different feature
C) I need to update the plan first
```

### Step 3: Review or Create Spec

If spec exists in `docs/specs/`:
```
Found the spec for this feature:

[Show key points from spec]

Acceptance Criteria:
- [ ] Criteria 1
- [ ] Criteria 2

Let's start implementing...
```

If no spec exists:
```
I don't see a detailed spec for this feature yet.

Want me to:
A) Create a quick spec now (5 min)
B) Build it based on the PRD description
C) You describe what you want, I'll build it
```

### Step 4: Implementation

Build in small steps:
```
Building: [Feature Name]

I'll do this in small steps so you can see progress:

Step 1 of 3: [What we're doing first]
[Implementation...]

Done! Here's what I created: [summary]

Moving to Step 2...
```

After each step, ask if it looks right:
```
Does this look good so far?

A) Yes, continue
B) Something's not right (tell me what)
```

### Step 5: Update Tracking

After feature is complete:

1. Mark step complete in `docs/plan.md`
2. Update `docs/activeContext.md`
3. Add entry to `docs/progress/changelog.md`

```
Feature complete!

Updated:
- [x] Marked Step X as done in plan
- [x] Updated activeContext.md
- [x] Added to changelog

Next feature: [Next step from plan]

Ready to continue? Say "next" or use /build again.
```

## Output

This command updates:
- `docs/activeContext.md` - Current status
- `docs/progress/changelog.md` - What was built
- `docs/plan.md` - Marks steps complete

## Tips

- Build one feature at a time
- Test as you go
- It's okay to ship imperfect code - iterate later
- If stuck, ask for help instead of guessing
