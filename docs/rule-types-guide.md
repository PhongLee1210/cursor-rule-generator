# Cursor Rule Types Guide

Understanding the different types of Cursor rules and when to use each one.

## Overview

The Cursor Rule Generator supports four distinct rule types, each serving a specific purpose in how and when the AI applies them.

## Rule Types

### 1. Manual Rules (`*-manual.mdc`)

**When to Use:**
- Rules that should only be invoked when explicitly requested
- Specialized formatting or transformation operations
- Context-specific guidelines that don't apply broadly

**Characteristics:**
- `alwaysApply: false`
- `globs:` (blank)
- `description:` (blank)
- Filename ends with `-manual.mdc`

**Example Use Cases:**
- Special code formatting for specific reports
- Unique data transformation procedures
- Project-specific workflows that need manual triggering

**Template:**
```markdown
---
description: 
globs: 
alwaysApply: false
---

# Manual Rule Name

## Critical Rules

- Rule 1
- Rule 2

## Examples

<example>
  Valid example here
</example>

<example type="invalid">
  Invalid example here
</example>
```

---

### 2. Auto Rules (`*-auto.mdc`)

**When to Use:**
- Rules that should automatically apply to specific file types or patterns
- Language-specific coding standards
- File-type specific formatting requirements

**Characteristics:**
- `alwaysApply: false`
- `globs:` Contains file patterns (e.g., `*.ts`, `*.py`, `src/components/**/*.tsx`)
- `description:` (blank)
- Filename ends with `-auto.mdc`

**Example Use Cases:**
- TypeScript coding standards for all `.ts` files
- React component structure for files in `src/components/`
- Python PEP 8 compliance for all `.py` files
- Test file structure for `*.test.ts` files

**Template:**
```markdown
---
description: 
globs: *.ts, *.tsx
alwaysApply: false
---

# TypeScript Auto Rule

## Critical Rules

- Always use strict type checking
- Prefer interfaces over type aliases for object shapes

## Examples

<example>
  interface User {
    id: string;
    name: string;
  }
</example>

<example type="invalid">
  type User = {
    id: any;
    name: any;
  }
</example>
```

**Glob Pattern Examples:**
- `*.ts` - All TypeScript files
- `*.test.js, *.test.ts` - All test files
- `src/components/**/*.tsx` - All TSX files in components directory
- `docs/**/*.md` - All Markdown files in docs

---

### 3. Always Rules (`*-always.mdc`)

**When to Use:**
- Global standards that apply to every conversation
- Core project principles that should never be forgotten
- Critical security or compliance requirements

**Characteristics:**
- `alwaysApply: true`
- `globs:` (blank)
- `description:` (blank)
- Filename ends with `-always.mdc`

**Example Use Cases:**
- Project-wide coding philosophy
- Security best practices
- Code review standards
- Communication style for the AI

**Template:**
```markdown
---
description: 
globs: 
alwaysApply: true
---

# Always Applied Global Rule

## Critical Rules

- Never commit secrets or API keys to version control
- Always consider security implications
- Prefer composition over inheritance

## Examples

<example>
  const apiKey = process.env.API_KEY;
</example>

<example type="invalid">
  const apiKey = "sk-1234567890abcdef"; // Hardcoded secret
</example>
```

**⚠️ Warning:** Use sparingly! Always rules are loaded in every chat, which can:
- Consume token budget quickly
- Slow down responses
- Create context clutter

Only use for truly universal standards.

---

### 4. Agent Select Rules (`*-agent.mdc`)

**When to Use:**
- Rules for specific scenarios or contexts
- Domain-specific guidelines
- Complex rules where the AI should intelligently decide when to apply

**Characteristics:**
- `alwaysApply: false`
- `globs:` (blank)
- `description:` **Must be comprehensive and detailed**
- Filename ends with `-agent.mdc`

**Example Use Cases:**
- API design standards (applied when working on API endpoints)
- Database schema rules (applied when modifying database code)
- Performance optimization guidelines (applied during performance work)
- Accessibility standards (applied to UI component work)

**Template:**
```markdown
---
description: This rule applies when working with React components in the application. It should be used during component creation, refactoring, or when reviewing component structure. Key scenarios include: creating new UI components, updating existing components for consistency, implementing design system changes, or resolving component-related issues. This ensures components follow project standards for structure, naming, props handling, and state management.
globs: 
alwaysApply: false
---

# React Component Standards

## Critical Rules

- Use functional components with hooks
- Extract complex logic into custom hooks
- Keep components under 200 lines
- Use TypeScript for prop types

## Examples

<example>
  interface ButtonProps {
    onClick: () => void;
    label: string;
    variant?: 'primary' | 'secondary';
  }

  export function Button({ onClick, label, variant = 'primary' }: ButtonProps) {
    return (
      <button className={`btn btn-${variant}`} onClick={onClick}>
        {label}
      </button>
    );
  }
</example>

<example type="invalid">
  // Missing TypeScript types, unclear naming
  export function Btn(props) {
    return <button onClick={props.fn}>{props.txt}</button>;
  }
</example>
```

**Key Point:** The description is crucial! It must provide enough context for the AI to understand:
- **When** to apply the rule
- **What** scenarios trigger it
- **Why** it's important
- **Where** in the codebase it applies

---

## Comparison Matrix

| Feature | Manual | Auto | Always | Agent Select |
|---------|--------|------|--------|--------------|
| **alwaysApply** | `false` | `false` | `true` | `false` |
| **Uses globs** | No | Yes | No | No |
| **Needs description** | No | No | No | Yes (detailed) |
| **AI decides when** | No | No | N/A | Yes |
| **Token impact** | Low | Medium | High | Medium |
| **User control** | Full | Pattern-based | None | Context-based |

---

## Decision Tree

```
Do ALL contexts need this rule?
├─ Yes → Always Rule (*-always.mdc)
└─ No → 
    ├─ Should apply to specific file patterns?
    │   ├─ Yes → Auto Rule (*-auto.mdc)
    │   └─ No →
    │       ├─ Should AI decide based on context?
    │       │   ├─ Yes → Agent Select Rule (*-agent.mdc)
    │       │   └─ No → Manual Rule (*-manual.mdc)
```

---

## Best Practices

### For All Rule Types

1. **Keep it concise** - Rules consume tokens; be brief but complete
2. **Include examples** - Both valid and invalid examples help the AI understand
3. **Use clear language** - Write for the AI, not humans
4. **One concept per rule** - Don't bundle multiple unrelated guidelines

### For Agent Select Rules Specifically

1. **Write comprehensive descriptions** - The AI relies on this to decide when to apply
2. **Be specific about scenarios** - List concrete situations that trigger the rule
3. **Mention file types or areas** - Help the AI understand the scope
4. **Explain the "why"** - Context helps the AI make better decisions

### For Always Rules

1. **Use extremely sparingly** - They're loaded in every chat
2. **Keep them short** - Minimize token consumption
3. **Only truly universal rules** - If it doesn't apply 100% of the time, use Agent Select instead

### For Auto Rules

1. **Use precise glob patterns** - Don't make them too broad
2. **Test your patterns** - Ensure they match the intended files
3. **Combine related patterns** - Use `*.ts, *.tsx` instead of separate rules

---

## Organizational Folders

Place rules in appropriate folders for better organization:

- `.cursor/rules/core-rules/` - Rule generation and Cursor behavior
- `.cursor/rules/global-rules/` - Universal project standards
- `.cursor/rules/my-rules/` - Personal rules (add to .gitignore)
- `.cursor/rules/testing-rules/` - Testing standards
- `.cursor/rules/tool-rules/` - Git, CLI, MCP tool usage
- `.cursor/rules/ts-rules/` - TypeScript language rules
- `.cursor/rules/py-rules/` - Python language rules
- `.cursor/rules/ui-rules/` - Frontend (HTML, CSS, React)
- `.cursor/rules/api-rules/` - API design and backend
- `.cursor/rules/db-rules/` - Database and schema rules

Create additional folders as your project needs grow.

---

## Common Mistakes to Avoid

❌ **Using Always Rules for language-specific standards**
→ Use Auto Rules with glob patterns instead

❌ **Empty or vague descriptions for Agent Select rules**
→ Write detailed, comprehensive descriptions

❌ **Too many Always Rules**
→ Converts most to Agent Select rules

❌ **Glob patterns in Agent Select rules**
→ Use Auto Rules for pattern-based application

❌ **Manual Rules for common scenarios**
→ Use Agent Select so the AI can help proactively

❌ **Grouping glob extensions with curly braces** `{ts,tsx}`
→ Use commas: `*.ts, *.tsx`

❌ **Quoting glob patterns** `"*.ts"`
→ Use without quotes: `*.ts`

---

## Examples by Project Type

### Web Application

- **Always:** Security standards, code review checklist
- **Auto:** 
  - `*.tsx` → React component standards
  - `*.test.ts` → Testing standards
  - `src/api/**/*.ts` → API route patterns
- **Agent Select:** Performance optimization, accessibility guidelines
- **Manual:** Specific migration scripts

### Python Data Science Project

- **Always:** Documentation standards, citation requirements
- **Auto:**
  - `*.py` → PEP 8 compliance
  - `notebooks/**/*.ipynb` → Notebook structure
  - `tests/**/*.py` → Pytest conventions
- **Agent Select:** Statistical analysis guidelines, visualization standards
- **Manual:** Data export formatting

### CLI Tool

- **Always:** Error message formatting, user output standards
- **Auto:**
  - `src/**/*.ts` → Command structure patterns
  - `*.test.ts` → Testing with mock inputs
- **Agent Select:** Help text generation, config file handling
- **Manual:** Build and release procedures

---

## Further Reading

- [Cursor Rules Documentation](https://cursor.sh)
- [Original Forum Post](https://forum.cursor.com/t/how-to-force-your-cursor-ai-agent-to-always-follow-your-rules-using-auto-rule-generation-techniques/80199)
- [Glob Pattern Reference](https://github.com/isaacs/minimatch)

