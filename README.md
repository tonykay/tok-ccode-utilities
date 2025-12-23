# Claude Code Plugin Marketplace - Utilities Collection

A curated collection of Claude Code plugins providing utilities for common development workflows including Ansible automation, Git repository management, and Showroom presentations.

## Overview

This marketplace contains multiple focused plugins, each providing specialized tools and workflows:

- **tok-ansible-utilities**: Ansible playbook development and automation tools
- **tok-git-utilities**: Git repository management utilities
- **tok-showroom-utilities**: Showroom presentation tools

## Installation

### Installing the Marketplace

1. Clone this repository or download it to your local machine
2. Add the marketplace to your Claude Code configuration:

```bash
# Add to your Claude Code settings
claude-code plugins add /path/to/tok-ccode-utilities
```

### Installing Individual Plugins

You can also install plugins individually by pointing directly to their directories:

```bash
claude-code plugins add /path/to/tok-ccode-utilities/tok-ansible-utilities
```

## Available Plugins

### tok-ansible-utilities

**Description**: Utilities for working with Ansible playbooks and automation

**Features**:
- `/ansible-check` - Run yamllint and ansible-lint validation
- `/ansible-review` - Comprehensive code review focused on modularity and best practices
- Ansible best practices rules and guidelines

**Use Cases**:
- Validating Ansible playbook syntax and style
- Reviewing Ansible code for modularity and maintainability
- Learning Ansible best practices

[View Plugin Details](./tok-ansible-utilities/README.md)

---

### tok-git-utilities

**Description**: Utilities for working with Git repositories

**Features**:
- `/catchup` - Get caught up on recent repository activity

**Use Cases**:
- Quickly understanding recent changes when returning to a project
- Onboarding team members to repository activity
- Creating daily/weekly development summaries

[View Plugin Details](./tok-git-utilities/README.md)

---

### tok-showroom-utilities

**Description**: Utilities for working with Showroom presentations

**Features**:
- (Coming soon)

**Use Cases**:
- (Coming soon)

[View Plugin Details](./tok-showroom-utilities/README.md)

---

## Plugin Structure

Each plugin follows the standard Claude Code plugin structure:

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json          # Plugin metadata
├── commands/                # Slash commands
│   └── command-name.md
├── skills/                  # Skills for specialized workflows
│   └── skill-name.md
├── rules/                   # Domain-specific rules and guidelines
│   └── rules-file.md
└── README.md               # Plugin documentation
```

## Creating Your Own Plugin

To extend this marketplace with your own plugin:

1. Create a new directory with your plugin name (e.g., `tok-yourplugin-utilities`)
2. Add the required `.claude-plugin/plugin.json` file:

```json
{
  "name": "tok-yourplugin-utilities",
  "description": "Description of your plugin",
  "version": "1.0.0",
  "author": {
    "name": "Your Name"
  }
}
```

3. Add your commands, skills, or rules in the appropriate directories
4. Update the marketplace configuration in `.claude-plugin/marketplace.json`:

```json
{
  "name": "tok-ccode-utilities",
  "owner": {
    "name": "Tony Kay"
  },
  "plugins": [
    {
      "name": "tok-yourplugin-utilities",
      "source": "./tok-yourplugin-utilities",
      "description": "Description of your plugin"
    }
  ]
}
```

5. Create a README.md for your plugin with usage examples

## Plugin Component Types

### Commands
Commands are invoked via slash commands (e.g., `/ansible-check`). They provide specific functionality and workflows.

**Structure**:
```markdown
---
description: Brief description of what the command does
---

# Command Name

[Detailed instructions for Claude Code on how to execute this command]
```

### Skills
Skills provide specialized knowledge and workflows for specific domains. They guide Claude Code through complex multi-step processes.

**Structure**:
```markdown
---
name: skill-name
description: Brief description of the skill
---

# Skill Title

[Detailed instructions, guidelines, and process flows]
```

### Rules
Rules provide domain-specific guidelines, best practices, and constraints that Claude Code should follow when working in that domain.

**Structure**:
```markdown
# Rules Title

[Best practices, guidelines, and rules organized by topic]
```

## Development Workflow

### Adding a New Command

1. Create a new `.md` file in the plugin's `commands/` directory
2. Use the frontmatter format to specify the description
3. Provide clear, detailed instructions for Claude Code
4. Test the command by invoking it in a Claude Code session

### Adding a New Skill

1. Create a new `.md` file in the plugin's `skills/` directory
2. Use the frontmatter format with `name` and `description`
3. Provide comprehensive guidance for the skill workflow
4. Include examples and output formats

### Adding Rules

1. Create a new `.md` file in the plugin's `rules/` directory
2. Organize rules by topic with clear headings
3. Provide rationale and examples for each rule
4. Keep rules focused and actionable

## Best Practices

### Plugin Design
- **Single Responsibility**: Each plugin should focus on one domain or tool
- **Clear Naming**: Use descriptive names that indicate the plugin's purpose
- **Modularity**: Keep commands, skills, and rules separate and focused
- **Documentation**: Provide clear README files with usage examples

### Command Design
- **Descriptive Names**: Use clear, action-oriented command names
- **Clear Instructions**: Provide unambiguous instructions for Claude Code
- **Error Handling**: Include guidance for handling errors and edge cases
- **Examples**: Show expected output formats

### Skill Design
- **Workflow-Oriented**: Guide Claude Code through multi-step processes
- **Comprehensive**: Cover all aspects of the specialized domain
- **Structured Output**: Define clear output formats
- **Reusable**: Make skills applicable across different contexts

## Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch
3. Add or modify plugins following the structure above
4. Test your changes
5. Submit a pull request with a clear description

## License

MIT License - See [LICENSE](./LICENSE) file for details

## Author

**Tony Kay**

## Version History

- **1.0.0** (2025-12-23)
  - Initial marketplace release
  - Added tok-ansible-utilities with ansible-check command and ansible-review skill
  - Added tok-git-utilities with catchup command
  - Added tok-showroom-utilities (placeholder)

## Support

For issues, questions, or suggestions:
- Open an issue in the repository
- Check existing documentation in plugin README files
- Review the Claude Code plugin documentation

## Resources

- [Claude Code Documentation](https://github.com/anthropics/claude-code)
- [Claude Code Plugin Guide](https://docs.anthropic.com/claude-code)
- [Ansible Best Practices](https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html)
