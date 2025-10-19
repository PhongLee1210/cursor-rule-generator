# Example Generation Prompts

This document contains various prompts you can use to generate rules from your best practices documents.

## Basic Generation Prompt

```
Objective: Generate individual Agent Select Cursor rules based on the best practices outlined in @docs/your-best-practices.md

Instructions:
1. For each distinct best practice, create a separate Agent Select rule file (.mdc)
2. Follow all formatting requirements from @rule-generating-agent
3. After generation, confirm success by listing the created rule files

@rule-generating-agent
```

---

## Language-Specific Rules Generation

### TypeScript Rules

```
Objective: Generate TypeScript-specific Auto rules based on @docs/typescript-best-practices.md

Instructions:
1. Create Auto rules that apply to TypeScript files (*.ts, *.tsx)
2. Each major category should be a separate rule file
3. Place rules in .cursor/rules/ts-rules/
4. Follow all formatting from @rule-generating-agent
5. Confirm success after generation

@rule-generating-agent
```

### Python Rules

```
Objective: Generate Python-specific Auto rules based on @docs/python-best-practices.md

Instructions:
1. Create Auto rules that apply to Python files (*.py)
2. Include PEP 8 compliance where relevant
3. Place rules in .cursor/rules/py-rules/
4. Follow all formatting from @rule-generating-agent
5. Confirm success after generation

@rule-generating-agent
```

---

## Testing Rules Generation

```
Objective: Generate testing standards as Auto rules based on @docs/testing-best-practices.md

Instructions:
1. Create Auto rules for test files (*.test.ts, *.test.js, *.spec.ts)
2. Include both unit and integration testing standards
3. Place rules in .cursor/rules/testing-rules/
4. Follow all formatting from @rule-generating-agent
5. Confirm success after generation

@rule-generating-agent
```

---

## UI/Component Rules Generation

```
Objective: Generate React component rules based on @docs/component-standards.md

Instructions:
1. Create Agent Select rules for component development scenarios
2. Focus on component structure, props, state management
3. Place rules in .cursor/rules/ui-rules/
4. Write comprehensive descriptions explaining when to apply each rule
5. Follow all formatting from @rule-generating-agent
6. Confirm success after generation

@rule-generating-agent
```

---

## API Design Rules Generation

```
Objective: Generate API design rules as Agent Select rules based on @docs/api-standards.md

Instructions:
1. Create Agent Select rules for API endpoint development
2. Include REST conventions, error handling, validation
3. Place rules in .cursor/rules/api-rules/
4. Write detailed descriptions for when to apply (e.g., "when creating or modifying API endpoints")
5. Follow all formatting from @rule-generating-agent
6. Confirm success after generation

@rule-generating-agent
```

---

## Git Commit Message Rules

```
Objective: Generate a Manual rule for git commit messages based on @docs/commit-standards.md

Instructions:
1. Create a single Manual rule for commit message formatting
2. Use Conventional Commits format
3. Place rule in .cursor/rules/tool-rules/
4. Follow all formatting from @rule-generating-agent
5. Confirm success after generation

@rule-generating-agent
```

---

## Multiple Documents at Once

```
Objective: Generate rules from multiple best practice documents

Instructions:
1. Review @docs/typescript-best-practices.md, @docs/testing-standards.md, and @docs/git-conventions.md
2. For each document, create appropriate rule files (Auto for TypeScript/testing, Manual for git)
3. Place rules in appropriate organizational folders (ts-rules/, testing-rules/, tool-rules/)
4. Follow all formatting from @rule-generating-agent
5. After generation, provide a summary list of all created rules organized by folder

@rule-generating-agent
```

---

## Updating Existing Rules

```
Objective: Update existing rule based on new best practices

Instructions:
1. Locate the existing rule at @.cursor/rules/ts-rules/naming-conventions-auto.mdc
2. Review the updated practices in @docs/updated-naming-standards.md
3. Update the rule file to reflect the new standards
4. Maintain the same rule type and structure
5. Follow all formatting from @rule-generating-agent
6. Confirm what was changed

@rule-generating-agent
```

---

## Creating Always Rules (Use Sparingly!)

```
Objective: Create a global Always rule for security practices

Instructions:
1. Review the critical security requirements in @docs/security-requirements.md
2. Create a single Always rule with only the most critical, universal security practices
3. Keep it extremely concise to minimize token usage
4. Place in .cursor/rules/global-rules/
5. Follow all formatting from @rule-generating-agent
6. Confirm success

Note: This rule will be loaded in EVERY chat, so keep it minimal!

@rule-generating-agent
```

---

## Research and Generate (Using AI for Best Practices)

### Step 1: Research Best Practices

```
Objective: Research and compile TypeScript best practices for a web application

Context:
- Technologies: TypeScript, React, Node.js, PostgreSQL
- Team size: Small (3-5 developers)
- Priorities: Code readability, maintainability, test coverage, type safety

Instructions:
1. Research established TypeScript best practices for web applications
2. Focus on practices relevant to our tech stack and priorities
3. Include sections on: naming conventions, type usage, error handling, async/await patterns, module organization
4. Organize findings into clear, actionable points
5. Format output as a Markdown document with appropriate headings
6. Save as docs/typescript-best-practices.md
```

### Step 2: Generate Rules from Research

```
Objective: Generate Cursor rules based on the researched best practices

Instructions:
1. Review @docs/typescript-best-practices.md (generated in previous step)
2. Create appropriate rule files (Auto for *.ts, *.tsx files and Agent Select for contextual guidelines)
3. Place rules in .cursor/rules/ts-rules/
4. Follow all formatting from @rule-generating-agent
5. Confirm success by listing all created rules

@rule-generating-agent
```

---

## Converting Existing Documentation

```
Objective: Convert our existing CONTRIBUTING.md into Cursor rules

Instructions:
1. Review @CONTRIBUTING.md
2. Identify distinct best practices and guidelines
3. Determine appropriate rule type for each (Auto, Agent Select, Manual, or Always)
4. Create rule files in appropriate organizational folders
5. Follow all formatting from @rule-generating-agent
6. After generation, provide a mapping showing which CONTRIBUTING.md sections became which rules

@rule-generating-agent
```

---

## Debugging/Validation Prompts

### Check Rule Format

```
Objective: Validate that existing rules follow proper format

Instructions:
1. Review all rule files in @.cursor/rules/ts-rules/
2. Check each against the template in @rule-generating-agent
3. Identify any formatting issues or missing required fields
4. List any rules that need correction
5. Do not modify files yet, just report issues
```

### List All Rules

```
Objective: Provide an inventory of all existing rules

Instructions:
1. Scan all subdirectories under .cursor/rules/
2. For each rule file found, list:
   - File path
   - Rule type (Manual, Auto, Always, or Agent Select)
   - Glob patterns (if applicable)
   - First line of description (if applicable)
3. Organize output by rule type
4. Include a count of rules by type
```

---

## Tips for Writing Effective Prompts

1. **Be Specific**: Clearly state what you want generated
2. **Reference Documents**: Use `@` to reference specific files
3. **Specify Rule Type**: Tell the AI what rule type to create (if you have a preference)
4. **Indicate Organization**: Specify which folder rules should go in
5. **Request Confirmation**: Ask for a summary of what was created
6. **Reference the Meta-Rule**: Always include `@rule-generating-agent` to ensure proper formatting

---

## Variable Template for Custom Prompts

Use this template to create your own custom generation prompts:

```
Objective: Generate {RULE_TYPE} rules based on {SOURCE_DOCUMENT}

Context:
- Technology: {TECHNOLOGY}
- Project Type: {PROJECT_TYPE}
- Specific Focus: {FOCUS_AREAS}

Instructions:
1. Review {SOURCE_DOCUMENT}
2. Create {NUMBER} {RULE_TYPE} rule files
3. {SPECIFIC_REQUIREMENTS}
4. Place rules in {DIRECTORY}
5. Follow all formatting from @rule-generating-agent
6. Confirm success by {CONFIRMATION_REQUEST}

@rule-generating-agent

---
Variable Definitions:
RULE_TYPE = "Agent Select" // Options: "Manual", "Auto", "Always", "Agent Select"
SOURCE_DOCUMENT = "@docs/your-document.md"
TECHNOLOGY = "TypeScript"
PROJECT_TYPE = "web application"
FOCUS_AREAS = "error handling, type safety, async patterns"
NUMBER = "individual" // or specific number like "5"
SPECIFIC_REQUIREMENTS = "Include both valid and invalid examples for each rule"
DIRECTORY = ".cursor/rules/ts-rules/"
CONFIRMATION_REQUEST = "listing all created file paths"
```

