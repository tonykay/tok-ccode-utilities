# Contributing to tok-ccode-utilities

Thank you for your interest in contributing to the tok-ccode-utilities marketplace!

## How to Contribute

### Adding a New Plugin

1. **Create Plugin Directory Structure**
   ```bash
   mkdir -p tok-yourplugin-utilities/.claude-plugin
   mkdir -p tok-yourplugin-utilities/commands
   mkdir -p tok-yourplugin-utilities/skills
   mkdir -p tok-yourplugin-utilities/rules
   ```

2. **Create plugin.json**
   ```json
   {
     "name": "tok-yourplugin-utilities",
     "description": "Brief description of your plugin",
     "version": "1.0.0",
     "author": {
       "name": "Your Name"
     }
   }
   ```

3. **Update marketplace.json**
   Add your plugin to `.claude-plugin/marketplace.json`:
   ```json
   {
     "name": "tok-yourplugin-utilities",
     "source": "./tok-yourplugin-utilities",
     "description": "Brief description of your plugin"
   }
   ```

4. **Create Plugin Components**
   - Commands in `commands/` directory
   - Skills in `skills/` directory
   - Rules in `rules/` directory

5. **Write Documentation**
   Create a comprehensive README.md for your plugin with:
   - Feature descriptions
   - Usage examples
   - Installation instructions
   - Use cases
   - Troubleshooting

### Adding Commands

Commands are slash commands that users invoke directly.

**File structure** (`commands/command-name.md`):
```markdown
---
description: Brief description of what the command does
---

# Command Name

[Detailed instructions for Claude Code on how to execute this command]

## Process
1. Step one
2. Step two
...

## Output Format
[Describe expected output]

## Error Handling
[How to handle errors]
```

**Best Practices**:
- Clear, descriptive command names
- Detailed step-by-step instructions
- Define expected output format
- Include error handling guidance
- Provide examples of successful execution

### Adding Skills

Skills provide specialized workflows and domain expertise.

**File structure** (`skills/skill-name.md`):
```markdown
---
name: skill-name
description: Brief description of the skill
---

# Skill Title

You are an expert in [domain] focused on [specific goal].

## [Section 1]
[Detailed guidance]

## [Section 2]
[More guidance]

## Process
[Step-by-step workflow]

## Output Format
[Expected output structure]
```

**Best Practices**:
- Comprehensive domain coverage
- Clear workflow instructions
- Structured output formats
- Reusable across contexts
- Expert-level guidance

### Adding Rules

Rules provide domain-specific guidelines and best practices.

**File structure** (`rules/domain-name.md`):
```markdown
# Domain Best Practices and Rules

## Topic 1
- Guideline 1
- Guideline 2

## Topic 2
- Guideline 1
- Guideline 2
```

**Best Practices**:
- Organize by topic
- Provide rationale for each rule
- Include examples
- Keep rules focused and actionable
- Reference authoritative sources

## Code Review Process

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-plugin-name
   ```
3. **Make your changes**
   - Follow the structure above
   - Write clear documentation
   - Test thoroughly
4. **Commit your changes**
   ```bash
   git add .
   git commit -m "Add tok-yourplugin-utilities with X feature"
   ```
5. **Push to your fork**
   ```bash
   git push origin feature/your-plugin-name
   ```
6. **Open a Pull Request**
   - Describe your changes clearly
   - Reference any related issues
   - Provide examples of usage

## Plugin Guidelines

### Naming Conventions
- Plugin names: `tok-[domain]-utilities`
- Command files: `command-name.md` (lowercase, hyphenated)
- Skill files: `skill-name.md` (lowercase, hyphenated)
- Rule files: `domain.md` (lowercase)

### Documentation Standards
- Every plugin must have a README.md
- Include practical examples
- Document prerequisites
- Provide troubleshooting guidance
- List use cases

### Quality Standards
- Commands must have clear instructions
- Skills must provide comprehensive guidance
- Rules must be well-organized and actionable
- All components must be tested
- Documentation must be clear and complete

## Testing

Before submitting:

1. **Test command execution**
   - Verify commands work as documented
   - Test with various inputs
   - Check error handling

2. **Validate JSON files**
   ```bash
   # Validate plugin.json
   python -m json.tool tok-yourplugin-utilities/.claude-plugin/plugin.json

   # Validate marketplace.json
   python -m json.tool .claude-plugin/marketplace.json
   ```

3. **Test documentation**
   - Verify all links work
   - Check markdown formatting
   - Ensure examples are accurate

## Questions?

- Open an issue for questions or discussions
- Check existing plugins for examples
- Review the main README.md for structure guidance

## License

All contributions will be licensed under the MIT License.
