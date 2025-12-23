# Ansible Best Practices and Rules

## Playbook Structure

### Organization
- Use clear, descriptive names for playbooks, roles, and tasks
- Organize playbooks into logical directories (e.g., `playbooks/`, `roles/`, `inventory/`)
- Keep playbooks focused on a single responsibility
- Use roles to encapsulate reusable functionality

### YAML Formatting
- Use 2 spaces for indentation (not tabs)
- Always use `---` at the start of YAML files
- Use `name:` for every task to improve readability and logging
- Quote strings that contain special characters or variables

## Task Best Practices

### Task Naming
- Use descriptive names that explain what the task does
- Start task names with a verb (e.g., "Install nginx", "Configure firewall")
- Be specific about what is being changed or verified

### Idempotency
- Ensure all tasks are idempotent (can be run multiple times safely)
- Use appropriate modules that handle idempotency (avoid `command` and `shell` when possible)
- When using `command` or `shell`, use `creates`, `removes`, or `changed_when` to ensure idempotency

### Variables
- Use meaningful variable names with underscores (e.g., `app_port`, `db_password`)
- Define variables in appropriate locations:
  - Host-specific: `host_vars/`
  - Group-specific: `group_vars/`
  - Role defaults: `roles/*/defaults/main.yml`
  - Role variables: `roles/*/vars/main.yml`
- Avoid hardcoding values; use variables instead
- Use `default()` filter for optional variables

## Module Usage

### Preferred Modules
- Use platform-specific modules over generic ones when available
  - `apt`/`yum`/`dnf` over `package` when you know the OS
  - `systemd` over `service` for systemd-based systems
- Use `copy` for small files, `template` for files with variables
- Use `file` module for directory and file management
- Prefer `uri` module over `shell` with `curl` or `wget`

### Module Parameters
- Use full module names (FQCN) for clarity: `ansible.builtin.copy` instead of `copy`
- Always specify `state` parameter explicitly when applicable
- Use `become: yes` (or `true`) when elevated privileges are needed
- Set appropriate `mode` for files and directories (e.g., `mode: '0644'`)

## Security

### Sensitive Data
- Never commit secrets or passwords to version control
- Use Ansible Vault for encrypting sensitive data
- Use `no_log: true` for tasks that handle sensitive information
- Store vault passwords securely (not in the repository)

### File Permissions
- Set restrictive permissions on sensitive files (e.g., `mode: '0600'` for private keys)
- Ensure proper ownership with `owner` and `group` parameters
- Validate SSL certificates in production (`validate_certs: yes`)

## Error Handling

### Task Control
- Use `failed_when` to define custom failure conditions
- Use `changed_when` to control when tasks report changes
- Use `ignore_errors: yes` sparingly and document why
- Use `block`/`rescue`/`always` for complex error handling

### Validation
- Use `assert` module to validate prerequisites
- Check for required variables at the start of playbooks
- Validate configuration before restarting services
- Use `check_mode` and `diff` for testing changes

## Performance

### Optimization
- Use `async` and `poll` for long-running tasks
- Enable fact caching to reduce gathering overhead
- Use `gather_facts: no` when facts aren't needed
- Limit fact gathering with `gather_subset`
- Use `serial` to control parallelism for rolling updates

### Efficiency
- Combine related tasks when possible
- Use `with_items` or `loop` instead of duplicating tasks
- Minimize the number of tasks by using appropriate modules
- Use tags to selectively run parts of playbooks

## Testing and Validation

### Syntax and Linting
- Run `ansible-playbook --syntax-check` before execution
- Use `ansible-lint` to check for common issues
- Use `yamllint` for YAML formatting validation
- Test playbooks in development/staging before production

### Check Mode
- Support `check_mode` in custom modules and tasks
- Test with `--check` flag before running changes
- Use `--diff` to preview changes

## Documentation

### Comments and Documentation
- Document complex logic with comments
- Maintain a README for each role explaining purpose, variables, and dependencies
- Document all variables in `defaults/main.yml` with comments
- Keep playbook documentation up to date

### Role Dependencies
- Document role dependencies in `meta/main.yml`
- Specify minimum Ansible version in role metadata
- List supported platforms in role metadata

## Inventory Management

### Structure
- Use inventory groups logically (by function, environment, location)
- Separate production and non-production inventories
- Use dynamic inventory for cloud environments
- Keep inventory organized and documented

### Variables
- Use `group_vars` for group-wide settings
- Use `host_vars` for host-specific settings
- Avoid inline inventory variables when possible
- Use inventory hierarchy to reduce duplication

## Version Control

### Git Practices
- Use `.gitignore` to exclude vault passwords and sensitive files
- Commit role defaults and document variables
- Use meaningful commit messages
- Tag stable versions of playbooks and roles
- Keep roles in separate repositories when shared across projects

## Handlers

### Handler Best Practices
- Name handlers clearly and consistently
- Use `listen` for handlers that should respond to multiple notifications
- Place handlers in `handlers/main.yml` within roles
- Avoid complex logic in handlers
- Remember handlers run once at the end, in the order defined

## Conditionals

### When Statements
- Use `when` for conditional task execution
- Combine conditions with `and`/`or` for readability
- Use `is defined` and `is not defined` to check variable existence
- Leverage facts for OS-specific conditions (e.g., `ansible_os_family`)

## Loops

### Loop Syntax
- Use modern `loop` syntax over legacy `with_*` when possible
- Use `loop_control` to set loop variable names for clarity
- Use `label` in `loop_control` to simplify output
- Consider `until` for retry logic

## Templates

### Jinja2 Templates
- Keep templates simple and readable
- Use filters appropriately (e.g., `default`, `mandatory`, `to_json`)
- Comment complex template logic
- Validate template output when possible
- Use template tests (e.g., `is defined`, `is file`)
