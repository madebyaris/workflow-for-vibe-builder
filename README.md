# Vibe Builder Rule Set

> A Cursor configuration that helps non-developers build product apps by thinking like Product Managers, not engineers.

## Philosophy

- **"For Vibe-builder, always think like a Product builder"**
- Problems are opportunities - even simple ones have value
- MVP first, ship fast, iterate based on feedback
- "Do MVP, deploy to market, see how it goes!"

## Quick Start

### 1. Copy to Your Project

Copy the `.cursor/` folder and `docs/` folder to your new project:

```
your-project/
├── .cursor/          # Copy this
│   ├── rules/
│   ├── skills/
│   └── commands/
└── docs/             # Copy this
    ├── activeContext.md
    ├── plan.md
    ├── prd.md
    ├── specs/
    ├── templates/
    └── progress/
```

### 2. Start in Plan Mode

Open Cursor and switch to **Plan Mode** (or Ask Mode). The AI will guide you through:

1. Understanding your problem
2. Creating a PRD
3. Defining MVP scope
4. Creating a build plan

### 3. Build in Agent Mode

Once your plan is approved, switch to **Agent Mode** and start building!

Use the commands:
- `/plan` - Start or revisit planning
- `/build` - Build the next feature
- `/ship` - Deploy your app

## Folder Structure

```
.cursor/
├── rules/                      # Always-on AI behavior
│   ├── vibe-builder.mdc        # Main rule (product thinking)
│   ├── prd-handler.mdc         # PRD interpretation
│   └── rule-writing-guide.mdc  # How to write new rules
│
├── skills/                     # Specialized capabilities
│   ├── researcher.md           # Problem discovery
│   └── spec-builder.md         # Create specifications
│
└── commands/                   # User-triggered actions
    ├── plan.md                 # /plan command
    ├── build.md                # /build command
    ├── ship.md                 # /ship command
    └── create-rule.md          # /create-rule command

docs/
├── activeContext.md            # Current project state (AI reads first)
├── plan.md                     # Your build plan
├── prd.md                      # Product Requirements
├── specs/                      # Feature specifications
├── templates/                  # Fill-in-the-blank templates
│   ├── prd-template.md
│   ├── plan-template.md
│   └── feature-template.md
└── progress/
    ├── changelog.md            # What's been built
    └── decisions.md            # Key decisions made
```

## How It Works

### The Workflow

```
Plan Mode          →        Agent Mode         →        Ship
    │                           │                        │
    ├─ Problem discovery        ├─ Build features        ├─ Pre-launch check
    ├─ Create/review PRD        ├─ Step by step          ├─ Deploy
    ├─ Define MVP scope         ├─ Update context        ├─ Gather feedback
    └─ Create build plan        └─ Mark progress         └─ Iterate
```

### First Run

When you start a new project, the AI will:

1. Detect it's a fresh start
2. Ask you to switch to Plan Mode
3. Guide you through planning questions
4. Create your PRD and build plan
5. Prompt you to approve and switch to Agent Mode

### Building

In Agent Mode, the AI will:

1. Check your plan for the next step
2. Review or create a spec for the feature
3. Build in small, testable increments
4. Update tracking files after each feature
5. Move to the next step

## Commands

| Command | What It Does |
|---------|--------------|
| `/plan` | Start or revisit the planning phase |
| `/build` | Start building the next feature |
| `/ship` | Run deployment checklist |
| `/create-rule` | Create a new Cursor rule (avoids hallucination) |

## Key Files

| File | Purpose | When Updated |
|------|---------|--------------|
| `docs/activeContext.md` | Current project state | After every significant change |
| `docs/plan.md` | Build plan and order | During planning, mark steps complete |
| `docs/prd.md` | Product requirements | During planning |
| `docs/progress/changelog.md` | What's been built | After each feature |
| `docs/progress/decisions.md` | Key decisions | When trade-offs are made |

## For Non-Developers

This rule set is designed for you! Here's what you need to know:

### You Focus On:
- What problem you're solving
- Who has this problem
- What "done" looks like
- Approving the plan

### The AI Handles:
- Technical decisions
- Writing code
- Explaining trade-offs in plain language
- Keeping everything organized

### Tips:
- **Start with Plan Mode** - Don't skip to building
- **Think small** - What's the minimum to test your idea?
- **Ship early** - Imperfect and live beats perfect and stuck
- **Iterate** - Learn from users, then improve

## Philosophy Quotes

From the creator's research:

> "The problem that looks too simple to solve, there's money on there"

> "If it works for me, then surely there's others with the same problem"

> "Do MVP, deploy to market, see how it goes!"

> "If it fails, just do another pivot or rebrand"

> "To make a billion dollar, you need to build a thing that it can easily be multiplier"

## Requirements

- [Cursor](https://cursor.com) IDE
- For Agent Skills: Cursor Nightly channel (optional, rules work on all versions)

## Learn Vibe Building

Want to learn how to build products as a non-developer? The creator offers teaching and guidance.

**Creator:** Aris Setiawan  
**Website:** [madebyaris.com](https://madebyaris.com)  
**Twitter:** [@arisberikut](https://x.com/arisberikut)

## License

MIT - Use freely, build great products!

---

Created by [Aris Setiawan](https://madebyaris.com) for Vibe Builders everywhere. 🔥
