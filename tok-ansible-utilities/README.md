# tok-ansible-utilities

A Claude Code plugin providing utilities for working with Ansible playbooks and automation, with a focus on modular, well-structured infrastructure as code.

## Features

### Commands

#### `/ansible-check`
Run yamllint and ansible-lint validation on Ansible files.

**Usage**:
```
/ansible-check playbooks/setup.yml
/ansible-check roles/webserver/tasks/*.yml
/ansible-check
```

**What it does**:
- Validates YAML syntax and formatting with yamllint
- Checks Ansible best practices with ansible-lint
- Reports issues with file path, line number, and severity
- Provides actionable suggestions for fixing issues
- Checks for tool availability and provides installation instructions if needed

**Example Output**:
```
Running YAML and Ansible linting checks...

Files to check:
- playbooks/setup.yml
- roles/webserver/tasks/main.yml

=== YAMLLINT RESULTS ===
playbooks/setup.yml:12:3: [error] wrong indentation: expected 2 but found 3
roles/webserver/tasks/main.yml:5:81: [warning] line too long (85 > 80 characters)

=== ANSIBLE-LINT RESULTS ===
playbooks/setup.yml:15: [E301] Command should not change things if nothing needs doing
roles/webserver/tasks/main.yml:8: [E106] Role name should use snake_case

=== SUMMARY ===
- Total files checked: 2
- YAML issues: 2 (1 error, 1 warning)
- Ansible issues: 2
- Overall status: FAIL
```

### Skills

#### `/ansible-review`
Comprehensive code review focused on modularity, structure, and best practices.

**Usage**:
```
/ansible-review
```

**What it does**:
- Analyzes Ansible project structure and organization
- Evaluates role design and modularity
- Checks compliance with best practices
- Assesses reusability and composability
- Reviews documentation quality
- Provides prioritized recommendations

**Review Focus Areas**:
- **Modular Design**: Role-based organization, task grouping, variable scoping
- **Code Structure**: Directory layout, file organization
- **Reusability**: Cross-environment compatibility, parameterization
- **Quality**: Naming conventions, idempotency, error handling
- **Best Practices**: YAML style, module usage, security
- **Performance**: Optimization, fact gathering, handler usage

**Example Output**:
```markdown
# Ansible Code Review

## Overview
Reviewed 3 roles and 2 playbooks in the webserver deployment project.

## Strengths
- Well-organized role structure with clear responsibilities
- Good use of handlers for service management
- Comprehensive variable documentation in defaults

## Issues Found

### Critical Issues
- **Hardcoded secrets in variables** (roles/webserver/vars/main.yml:12)
  - Problem: Database password stored in plaintext
  - Impact: Security vulnerability, secrets exposed in version control
  - Recommendation: Use Ansible Vault to encrypt sensitive variables

### Major Issues
- **Non-idempotent shell command** (roles/webserver/tasks/install.yml:25)
  - Problem: Shell command runs every time without checking if needed
  - Impact: Unnecessary changes reported, potential for drift
  - Recommendation: Add 'creates' parameter or use appropriate module

## Modularity Assessment
- **Role Design**: Roles are well-scoped with single responsibilities
- **Reusability**: Good parameterization, but some OS assumptions limit portability
- **Composability**: Clean role dependencies, minimal coupling
- **Separation of Concerns**: Configuration well-separated from deployment

## Recommended Refactoring
1. Extract common tasks into a shared role to reduce duplication
2. Add platform detection and conditional logic for multi-OS support
3. Create role templates for faster new role creation

## Summary
Needs Work - Address critical security issues before deployment.
Next steps: Implement Ansible Vault, fix idempotency issues, then re-review.
```

### Rules

#### Ansible Best Practices
Comprehensive guidelines for writing maintainable, modular Ansible code.

**Topics Covered**:
- Playbook structure and organization
- Task naming and idempotency
- Module selection and usage
- Security and sensitive data handling
- Error handling and validation
- Performance optimization
- Testing and validation
- Documentation standards
- Inventory management
- Version control practices
- Handlers, conditionals, loops, and templates

## Installation

### Install the Plugin

```bash
claude-code plugins add /path/to/tok-ccode-utilities/tok-ansible-utilities
```

### Prerequisites

For full functionality, install these tools:

```bash
# Install yamllint
pip install yamllint
# or
brew install yamllint

# Install ansible-lint
pip install ansible-lint
```

## Use Cases

### Validating Playbooks Before Commit
```
/ansible-check playbooks/*.yml roles/*/tasks/*.yml
```
Run this before committing to catch syntax errors and style violations.

### Code Review for Pull Requests
```
/ansible-review
```
Use this to get a comprehensive review of Ansible code changes, focusing on modularity and maintainability.

### Learning Best Practices
Read the [Ansible best practices rules](./rules/ansible.md) to understand how to structure your Ansible projects for maximum maintainability.

### Refactoring Legacy Code
```
/ansible-review
```
Get recommendations on how to improve existing Ansible code, with specific refactoring suggestions prioritized by impact.

## Configuration

### Custom yamllint Configuration
Create a `.yamllint` file in your project root to customize YAML linting rules:

```yaml
extends: default
rules:
  line-length:
    max: 120
  indentation:
    spaces: 2
```

### Custom ansible-lint Configuration
Create a `.ansible-lint` file in your project root:

```yaml
skip_list:
  - '106'  # Role name should use snake_case
warn_list:
  - '301'  # Command should not change things
```

## Project Structure

```
tok-ansible-utilities/
├── .claude-plugin/
│   └── plugin.json          # Plugin metadata
├── commands/
│   └── ansible-check.md     # Linting command
├── skills/
│   └── ansible-review.md    # Code review skill
├── rules/
│   └── ansible.md          # Best practices guidelines
└── README.md               # This file
```

## Contributing

Contributions welcome! To add new commands or improve existing ones:

1. Follow the existing command/skill structure
2. Use clear frontmatter with descriptions
3. Provide comprehensive instructions for Claude Code
4. Include examples and expected outputs
5. Test thoroughly with various Ansible projects

## Best Practices

When using this plugin:

1. **Run checks regularly**: Use `/ansible-check` before committing code
2. **Review before merging**: Use `/ansible-review` on pull requests
3. **Follow the rules**: Reference the rules file when writing new playbooks
4. **Iterate on feedback**: Address issues found by linting and review
5. **Document your code**: Maintain README files for roles and playbooks

## Examples

### Example 1: New Role Development
```bash
# Create new role
ansible-galaxy init roles/myapp

# Edit tasks, add variables, create templates

# Check syntax
/ansible-check roles/myapp/tasks/*.yml

# Review structure
/ansible-review
```

### Example 2: Refactoring Existing Playbook
```bash
# Get review of current state
/ansible-review

# Address critical and major issues

# Verify improvements
/ansible-check playbooks/*.yml

# Re-review
/ansible-review
```

### Example 3: Pre-commit Validation
```bash
# Check all changed files
/ansible-check $(git diff --name-only | grep -E '\\.yml$')
```

## Troubleshooting

### yamllint or ansible-lint not found
Install the tools using pip or your system package manager:
```bash
pip install yamllint ansible-lint
```

### False positives from linters
Configure exceptions in `.yamllint` or `.ansible-lint` files in your project root.

### Review seems too strict
The review skill focuses on production-grade modularity and maintainability. For learning projects, use it as guidance rather than strict requirements.

## Resources

- [Ansible Documentation](https://docs.ansible.com/)
- [Ansible Best Practices](https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html)
- [yamllint Documentation](https://yamllint.readthedocs.io/)
- [ansible-lint Documentation](https://ansible-lint.readthedocs.io/)

## Version History

- **1.0.0** (2025-12-23)
  - Initial release
  - Added `/ansible-check` command
  - Added `/ansible-review` skill
  - Added comprehensive best practices rules

## License

MIT License

## Author

**Tony Kay**
