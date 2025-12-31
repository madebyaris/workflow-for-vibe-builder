# /create-rule - Create a New Cursor Rule

Generate a well-structured Cursor rule file to avoid hallucination and maintain consistency.

## What This Command Does

1. Asks what the rule should do
2. Generates a properly formatted `.mdc` file
3. Places it in `.cursor/rules/`
4. Follows best practices for Cursor rules

## When to Use

- Adding new AI behavior to your project
- Creating project-specific guidelines
- Defining coding standards
- Setting up workflow rules

## Instructions

When the user runs this command:

### Step 1: Gather Requirements

Ask these questions one at a time:

```
Let's create a new Cursor rule.

1. **Rule Name**: What should this rule be called?
   (e.g., "code-style", "testing", "api-patterns")

2. **Purpose**: What should this rule make the AI do?
   (e.g., "Always use TypeScript", "Follow our naming conventions")

3. **When to Apply**: Should this rule apply to:
   A) All files (alwaysApply: true)
   B) Specific file types (e.g., *.ts, *.jsx)
   C) Specific folders (e.g., src/components/*)
```

### Step 2: Generate the Rule

Use this template structure:

```markdown
---
description: [One-line description of what this rule does]
globs: [File patterns OR **/* for all]
alwaysApply: [true/false]
---

# [Rule Name]

[2-3 sentence explanation of the rule's purpose]

---

## When This Rule Applies

[Describe the conditions/context]

---

## Instructions

### Do This

- [Specific instruction 1]
- [Specific instruction 2]
- [Specific instruction 3]

### Don't Do This

- [Anti-pattern 1]
- [Anti-pattern 2]

---

## Examples

### Good Example

```[language]
[Code example showing correct behavior]
```

### Bad Example

```[language]
[Code example showing what to avoid]
```

---

## References

- [Link to relevant docs or files]
```

### Step 3: Validate the Rule

Before saving, check:

```
Rule Validation Checklist:

- [ ] Has clear, specific description
- [ ] Globs pattern is correct
- [ ] Instructions are actionable (not vague)
- [ ] Includes examples where helpful
- [ ] No contradictions with existing rules
```

### Step 4: Save the Rule

Save to: `.cursor/rules/[rule-name].mdc`

```
Rule created!

Saved to: .cursor/rules/[rule-name].mdc

The rule is now active. Test it by:
1. Opening a file that matches the glob pattern
2. Asking the AI to do something related to this rule
3. Verify it follows the new guidelines
```

## Rule Writing Best Practices

### Be Specific, Not Vague

❌ Bad: "Write good code"
✅ Good: "Use camelCase for variables, PascalCase for components"

### Use Action Words

❌ Bad: "Code should be clean"
✅ Good: "Extract functions longer than 20 lines into smaller functions"

### Include Context

❌ Bad: "Use proper error handling"
✅ Good: "Wrap async operations in try/catch and log errors to console with context"

### Avoid Contradictions

Before creating a rule, check existing rules in `.cursor/rules/` to avoid conflicts.

## Common Rule Types

### Code Style Rule
```
---
description: Enforce consistent code formatting and naming conventions
globs: "**/*.{ts,tsx,js,jsx}"
alwaysApply: false
---
```

### Testing Rule
```
---
description: Guidelines for writing tests
globs: "**/*.test.{ts,tsx,js,jsx}"
alwaysApply: false
---
```

### Component Rule
```
---
description: React component patterns and structure
globs: "**/components/**/*.{tsx,jsx}"
alwaysApply: false
---
```

### API Rule
```
---
description: API route patterns and error handling
globs: "**/api/**/*.{ts,js}"
alwaysApply: false
---
```

### Documentation Rule
```
---
description: How to write and maintain documentation
globs: "**/*.md"
alwaysApply: false
---
```

## Frontmatter Options

| Field | Required | Description |
|-------|----------|-------------|
| `description` | Yes | One-line summary (shown in rule picker) |
| `globs` | No | File patterns to match (e.g., `"**/*.ts"`) |
| `alwaysApply` | No | If `true`, applies to all files regardless of globs |

### Glob Pattern Examples

| Pattern | Matches |
|---------|---------|
| `**/*` | All files |
| `**/*.ts` | All TypeScript files |
| `**/*.{ts,tsx}` | All TS and TSX files |
| `src/**/*` | All files in src folder |
| `**/components/**/*.tsx` | TSX files in any components folder |
| `!**/node_modules/**` | Exclude node_modules |

## Output

This command creates:
- `.cursor/rules/[rule-name].mdc` - The new rule file

After creation, the rule is immediately active in Cursor.
