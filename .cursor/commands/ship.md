# /ship - Deployment Checklist

Prepare and deploy your MVP to the world.

## What This Command Does

1. Reviews what's been built
2. Runs through a pre-launch checklist
3. Guides deployment process
4. Sets up for feedback collection

## When to Use

- MVP features are complete
- Ready to show users
- Want to deploy an update

## Instructions

When the user runs this command:

### Step 1: Review Status

```
Ship Mode: Pre-Launch Check

Let me see what we've built...

Checking docs/plan.md for MVP features:
- [x] Feature 1 - Complete
- [x] Feature 2 - Complete
- [ ] Feature 3 - Not started

MVP Status: 2 of 3 features complete
```

If not all MVP features are done:
```
Heads up: Not all MVP features are complete.

Options:
A) Ship anyway with what we have (recommended for fast feedback)
B) Finish remaining features first
C) Remove incomplete features from MVP scope

What would you like to do?
```

### Step 2: Pre-Launch Checklist

```
Pre-Launch Checklist:

Basic Functionality:
- [ ] Core feature works end-to-end
- [ ] No obvious errors when using the app
- [ ] Tested on your device/browser

Content:
- [ ] App name is set
- [ ] Basic descriptions are in place
- [ ] No placeholder text remaining

Technical (I'll help with these):
- [ ] Environment variables configured
- [ ] Database/storage ready
- [ ] Deployment target selected

Let's go through these one by one...
```

### Step 3: Choose Deployment Target

```
Where do you want to deploy?

Common options for quick deployment:
A) Vercel - Great for web apps (free tier)
B) Netlify - Similar to Vercel (free tier)
C) Railway - Good for apps with databases
D) Other - Tell me where

Which one?
```

### Step 4: Deployment Guide

Based on their choice, provide step-by-step deployment:
```
Deploying to [Platform]:

Step 1: [First action]
Step 2: [Second action]
Step 3: [Third action]

I'll guide you through each step. Ready?
```

### Step 5: Post-Launch

After deployment:
```
Congratulations! Your app is LIVE!

URL: [deployment URL]

Next steps:

1. Test it yourself at the live URL
2. Share with 3-5 people for feedback
3. Watch for issues and gather feedback

Remember: This is just the beginning!
"If it fails, just do another pivot or rebrand"

Want me to update the docs to reflect this launch?
```

### Step 6: Update Records

```
Updating project records...

- [x] Updated docs/activeContext.md with launch status
- [x] Added launch entry to docs/progress/changelog.md
- [x] Recorded deployment details

Your app is shipped! Time to get feedback.
```

## Post-Launch Tracking

Create a simple feedback tracking section:
```
## Feedback Collection

Track feedback here:

| Date | Source | Feedback | Action Taken |
|------|--------|----------|--------------|
|      |        |          |              |

Common feedback themes:
- 
```

## Deployment Platforms Quick Reference

| Platform | Best For | Pricing |
|----------|----------|---------|
| Vercel | Next.js, React apps | Free tier available |
| Netlify | Static sites, Jamstack | Free tier available |
| Railway | Full-stack with DB | Free tier limited |
| Render | APIs, full-stack | Free tier available |
| Fly.io | Docker apps | Free tier available |

## Remember

> "Do MVP, deploy to market, see how it goes!"

> "To make a billion dollar, you need to build a thing that it can easily be multiplier"

Ship fast. Learn from users. Iterate.
