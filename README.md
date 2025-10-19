# Cursor Rule Generator

A powerful system for automatically generating and managing structured Cursor AI rules to ensure consistent code quality and AI behavior across your projects.

## 🎯 What is This?

This repository implements an **auto-rule generation system** for Cursor AI that helps you:

- 📝 Create structured, consistent Cursor rule files (`.mdc`)
- 🤖 Use AI to generate rules from documented best practices
- 🎓 Force your Cursor AI Agent to always follow your project standards
- 📚 Maintain organized rule hierarchies for different domains

## 🚀 Quick Start

### 1. Copy the Rule Generator to Your Project

Copy the `.cursor` directory from this repository to your project root:

```bash
cp -r .cursor /path/to/your/project/
```

### 2. Configure Cursor Settings (Optional but Recommended)

Add this to your Cursor settings to prevent rules from being lost during updates:

```json
{
  "workbench.editorAssociations": {
    "*.mdc": "default"
  }
}
```

### 3. Document Your Best Practices

Create a document with your project's best practices (see `docs/example-best-practices.md` for a template).

### 4. Generate Rules

1. Open Cursor Chat/Repo Prompt
2. Reference your best practices document: `@docs/your-best-practices.md`
3. Use the generation prompt (see below)

## 📖 How It Works

### The Meta-Rule System

The core of this system is a **meta-rule** (`rule-generating-agent.mdc`) that teaches the AI how to create other rules correctly. This ensures:

- ✅ Consistent formatting across all rules
- ✅ Proper organization and discoverability
- ✅ Effective rule application by the AI

### Rule Types

The system supports four types of rules:

1. **Manual Rules** (`*-manual.mdc`)
   - Manually invoked when needed
   - `alwaysApply: false`, blank globs and description

2. **Auto Rules** (`*-auto.mdc`)
   - Automatically applied to specific file patterns
   - Uses glob patterns to match files
   - `alwaysApply: false`

3. **Always Rules** (`*-always.mdc`)
   - Applied to every chat and command
   - `alwaysApply: true`

4. **Agent Select Rules** (`*-agent.mdc`)
   - AI decides when to apply based on context
   - Requires comprehensive description
   - `alwaysApply: false`

### Rule Organization

Rules are organized into folders under `.cursor/rules/`:

- `core-rules/` - Cursor agent behavior and rule generation
- `global-rules/` - Always applied to every context
- `my-rules/` - Personal rules (add to .gitignore for shared repos)
- `testing-rules/` - Testing standards
- `tool-rules/` - Tool-specific rules (git, MCP tools, etc.)
- `ts-rules/` - TypeScript language rules
- `py-rules/` - Python language rules
- `ui-rules/` - HTML, CSS, React rules

Create additional folders as needed following similar conventions.

## 💡 Usage Example

### Step 1: Create a Best Practices Document

```markdown
# TypeScript Best Practices

## Use Consistent Naming Conventions
- Variables and functions: camelCase
- Classes and interfaces: PascalCase
- Constants: UPPER_SNAKE_CASE

## Add Documentation Comments
Public functions should have clear JSDoc comments explaining purpose, parameters, and return values.

## Handle Errors Gracefully
Use try-catch blocks and proper error handling instead of letting applications crash.
```

### Step 2: Generate Rules

Use this prompt in Cursor Chat:

```
Objective: Generate individual Agent Select Cursor rules based on the best practices outlined in @docs/typescript-best-practices.md

Instructions:
1. For each distinct best practice, create a separate Agent Select rule file (.mdc)
2. Follow all formatting requirements from @rule-generating-agent
3. After generation, confirm success by listing the created rule files

@rule-generating-agent
```

### Step 3: Review and Apply

The AI will generate properly formatted `.mdc` files. Review and apply the changes.

## 📁 Project Structure

```
cursor-rule-generator/
├── .cursor/
│   └── rules/
│       ├── core-rules/
│       │   └── rule-generating-agent.mdc
│       └── example-rules/
│           ├── consistent-naming-agent.mdc
│           ├── documentation-comments-agent.mdc
│           └── error-handling-agent.mdc
├── docs/
│   ├── example-best-practices.md
│   └── rule-types-guide.md
├── examples/
│   └── generation-prompts.md
└── README.md
```

## 🎨 Rule File Template

```markdown
---
description: Comprehensive description that provides full context and clearly indicates when this rule should be applied
globs: 
alwaysApply: false
---

# Rule Title

## Critical Rules

- Concise, bulleted list of actionable rules the agent MUST follow

## Examples

<example>
{valid rule application}
</example>

<example type="invalid">
{invalid rule application}
</example>
```

## 🔍 Advanced Tips

### Using AI for Best Practices Research

Leverage AI models (Claude, GPT-4, Perplexity) to help generate best practices documents:

```
Objective: Research and compile best practices for {TECHNOLOGY} within {PROJECT_TYPE}

Context:
- Technologies: {LIST_TECHNOLOGIES}
- Team size: {TEAM_SIZE}
- Priorities: {PRIORITIES}

Instructions:
1. Research established best practices
2. Focus on practices relevant to our priorities
3. Organize into clear, actionable points
4. Format as Markdown with appropriate headings
```

### Glob Pattern Examples

- Language files: `*.ts`, `*.py`, `*.js`
- Test files: `*.test.ts`, `*.test.js`
- Components: `src/components/**/*.tsx`
- Documentation: `docs/**/*.md`, `*.md`
- Multiple patterns: `*.js, *.ts, *.tsx`

## 📝 Credits

This implementation is based on the excellent work by:

- **ultrawideturbolife** - Original tutorial on Cursor Forums
- **BMad** - [cursor-custom-agents-rules-generator](https://github.com/BMad0/cursor-custom-agents-rules-generator) project

## 🤝 Contributing

Contributions are welcome! Feel free to:

- Submit example rules
- Improve documentation
- Share best practices templates
- Report issues or suggest improvements

## 📄 License

MIT License - Feel free to use this in your projects!

## 🔗 Resources

- [Original Forum Post](https://forum.cursor.com/t/how-to-force-your-cursor-ai-agent-to-always-follow-your-rules-using-auto-rule-generation-techniques/80199)
- [Cursor Documentation](https://cursor.sh)
- [BMad's Rule Generator](https://github.com/BMad0/cursor-custom-agents-rules-generator)

---

**Made with ❤️ for the Cursor AI community**

