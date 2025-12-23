# tok-git-utilities

A Claude Code plugin providing utilities for working with Git repositories and staying up-to-date with project changes.

## Features

### Commands

#### `/catchup`
Get caught up on recent repository activity.

**Usage**:
```
/catchup
```

**What it does**:
- Reads the last 5 commits in the repository
- Analyzes the changes and their context
- Provides a concise summary of recent activity
- Helps you understand what's been happening in the project

**Example Output**:
```markdown
# Repository Catch-Up

## Recent Activity Summary
Based on the last 5 commits, here's what's been happening:

### Key Changes
- **Authentication System Overhaul** (3 commits)
  - Migrated from JWT to session-based authentication
  - Added Redis for session storage
  - Updated login/logout flows

- **Bug Fixes** (2 commits)
  - Fixed user profile page crash on missing avatar
  - Resolved race condition in payment processing

### Files Most Changed
- `src/auth/session.ts` (new file, 145 lines)
- `src/auth/jwt.ts` (deleted)
- `src/routes/login.ts` (modified, +50/-30 lines)
- `config/redis.ts` (new file, 25 lines)

### Active Areas
- Authentication and session management
- User profile features
- Payment processing stability

### What You Should Know
1. Session-based auth is now in place - JWT code has been removed
2. Redis is now a required dependency for sessions
3. Login flow has changed - check updated documentation
4. Payment processing race condition has been fixed

### Recommended Next Steps
- Review the session implementation in `src/auth/session.ts`
- Update your local environment to include Redis
- Check if any of your work conflicts with the auth changes
```

**When to Use**:
- Starting work after being away from the project
- After pulling changes from the remote repository
- When joining a new project or team
- Before starting new work to understand current context
- During standup/sync meetings for team updates

## Installation

### Install the Plugin

```bash
claude-code plugins add /path/to/tok-ccode-utilities/tok-git-utilities
```

### Prerequisites

- Git repository (the command works in any git repository)
- No additional tools required

## Use Cases

### Starting Your Work Day
```
/catchup
```
Get a summary of what happened since you last worked on the project.

### After Pulling Changes
```bash
git pull
/catchup
```
Understand what changed after pulling from remote.

### Onboarding to a Project
```
/catchup
```
Get oriented with recent development activity in an unfamiliar repository.

### Daily Standups
```
/catchup
```
Quickly review recent team activity before your standup meeting.

### Code Review Context
```
/catchup
```
Understand the broader context before reviewing pull requests.

## Configuration

### Customizing Commit Count
By default, `/catchup` analyzes the last 5 commits. This can be mentioned in your request:
```
/catchup (show me the last 10 commits)
```

### Focus Areas
You can ask for specific focus:
```
/catchup (focus on authentication changes)
/catchup (what changed in the API?)
/catchup (summarize frontend work)
```

## Project Structure

```
tok-git-utilities/
├── .claude-plugin/
│   └── plugin.json          # Plugin metadata
├── commands/
│   └── catchup.md          # Catch-up command
└── README.md               # This file
```

## Contributing

Contributions welcome! Ideas for new commands:

- `/git-summary` - Summarize changes between branches
- `/commit-analyze` - Deep dive into a specific commit
- `/branch-compare` - Compare two branches
- `/pr-summary` - Summarize pull request changes
- `/release-notes` - Generate release notes from commits

To contribute:
1. Follow the existing command structure
2. Use clear frontmatter with descriptions
3. Provide comprehensive instructions for Claude Code
4. Include examples and expected outputs
5. Test with various repository types

## Best Practices

When using this plugin:

1. **Run on pull**: Use `/catchup` after pulling changes from remote
2. **Start of day**: Make it part of your morning routine
3. **Before new work**: Understand context before starting new features
4. **Team sync**: Use before meetings to stay informed
5. **Combine with git log**: Use alongside traditional git commands for deeper investigation

## Examples

### Example 1: Morning Routine
```bash
# Pull latest changes
git pull origin main

# Get caught up
/catchup

# Start work with full context
```

### Example 2: After a Break
```bash
# Returning after a week away
/catchup

# Follow up on specific area
/catchup (what changed in the database schema?)
```

### Example 3: New Team Member
```bash
# First day on the project
/catchup

# Understand recent priorities and active development
```

### Example 4: Pre-code Review
```bash
# Before reviewing PRs
/catchup

# Understand context for the changes being reviewed
```

## Advanced Usage

### Combining with Git Commands

The `/catchup` command works great alongside standard git commands:

```bash
# See detailed commit history
git log --oneline -10

# Get AI summary of those commits
/catchup

# Dive into specific files
git diff HEAD~5 path/to/file

# Ask follow-up questions
"Explain the changes to authentication.ts"
```

### Integration with Workflows

Add to your daily workflow:

```bash
#!/bin/bash
# morning-sync.sh
git checkout main
git pull origin main
echo "Running catchup..."
# Then invoke /catchup in Claude Code
```

## Troubleshooting

### No commits found
- Make sure you're in a git repository
- Check if the repository has any commits: `git log`

### Too much detail
- Ask for a higher-level summary: `/catchup (high-level overview only)`

### Not enough detail
- Request more commits: `/catchup (show last 10 commits)`
- Ask follow-up questions about specific changes

## Future Enhancements

Planned features:
- Branch comparison and analysis
- Pull request summarization
- Automatic release note generation
- Commit pattern analysis
- Team activity insights
- Integration with issue trackers

## Resources

- [Git Documentation](https://git-scm.com/doc)
- [Pro Git Book](https://git-scm.com/book/en/v2)
- [Git Best Practices](https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project)

## Version History

- **1.0.0** (2025-12-23)
  - Initial release
  - Added `/catchup` command

## License

MIT License

## Author

**Tony Kay**
