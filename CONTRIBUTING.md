# Contributing to Cursor Rule Generator

Thank you for your interest in contributing! This document provides guidelines for contributing to this project.

## How to Contribute

### Reporting Issues

- Check if the issue already exists
- Use clear, descriptive titles
- Include steps to reproduce for bugs
- Provide examples of expected vs actual behavior

### Submitting Changes

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Test your changes
5. Commit using conventional commits format
6. Push to your fork
7. Open a Pull Request

## Conventional Commits

Use the following format for commit messages:

```
type(scope): description

[optional body]

[optional footer]
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

Examples:
- `feat(rules): add Python rule examples`
- `docs(readme): update installation instructions`
- `fix(template): correct frontmatter format`

## Adding New Content

### Adding Example Rules

1. Place in `.cursor/rules/example-rules/`
2. Follow the proper rule format from `rule-generating-agent.mdc`
3. Include both valid and invalid examples
4. Use clear, descriptive names ending with the rule type (`-agent.mdc`, `-auto.mdc`, etc.)

### Adding Best Practices Documents

1. Place in `docs/`
2. Use clear markdown formatting
3. Include code examples
4. Organize into logical sections
5. Add to README if it's a significant addition

### Adding Generation Prompts

1. Add to `examples/generation-prompts.md`
2. Include clear objective and instructions
3. Show variable definitions
4. Explain when to use the prompt

## Code of Conduct

- Be respectful and inclusive
- Welcome newcomers
- Accept constructive criticism
- Focus on what's best for the community

## Questions?

Feel free to open an issue for questions or discussions!

