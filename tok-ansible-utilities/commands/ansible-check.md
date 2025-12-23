---
description: Run yamllint and ansible-lint on Ansible files
---

# Ansible Check

Run both yamllint and ansible-lint on specified Ansible files (playbooks, roles, tasks) to validate syntax and check for common issues.

## Process

1. Accept file paths or glob patterns from the user (e.g., `playbooks/*.yml`, `roles/*/tasks/main.yml`, or specific files)
2. If no files specified, check for common Ansible files in the current directory:
   - `*.yml` and `*.yaml` files in current directory
   - Files in `playbooks/`, `roles/`, `tasks/` directories
3. Run yamllint on the files to check YAML syntax and formatting
4. Run ansible-lint on the files to check for Ansible best practices
5. Report results with clear categorization:
   - YAML syntax/formatting issues (from yamllint)
   - Ansible best practice violations (from ansible-lint)
6. For each issue found, provide:
   - File path and line number
   - Issue description
   - Severity level (error, warning)
   - Suggestion for fixing when applicable

## Prerequisites Check

Before running the linters, verify that both tools are installed:
- Check for `yamllint` command availability
- Check for `ansible-lint` command availability
- If either is missing, inform the user and provide installation instructions:
  - yamllint: `pip install yamllint` or `brew install yamllint`
  - ansible-lint: `pip install ansible-lint`

## Output Format

Present results in a clear, organized format:

```
Running YAML and Ansible linting checks...

Files to check:
- playbooks/setup.yml
- roles/webserver/tasks/main.yml

=== YAMLLINT RESULTS ===
[Report yamllint findings]

=== ANSIBLE-LINT RESULTS ===
[Report ansible-lint findings]

=== SUMMARY ===
- Total files checked: X
- YAML issues: Y
- Ansible issues: Z
- Overall status: PASS/FAIL
```

## Error Handling

- If a file doesn't exist, report it clearly
- If a file is not valid YAML, report the parsing error
- If tools output unexpected formats, handle gracefully and show raw output
- Provide actionable next steps when issues are found
