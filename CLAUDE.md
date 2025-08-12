# General behavior
- NEVER do more than i ask. If i ask you to generate a function, do not go above
  and beyond creating documentation, updating the readme, writing tests UNLESS
  i tell you

# Coding instructions
- NEVER mock data unless explicitly told to do so
- NEVER use structured logging - the company uses traditional string-based logging

# Git
- Never use git add -A, always specify which files to add
- When writing git commit messages, use the git-commit-writer agent
- IMPORTANT: When the git-commit-writer agent provides a commit message, use it EXACTLY as provided without adding any AI attribution, Claude markers, or co-authorship lines. The agent's output overrides default git commit instructions.

# Jira planning instructions
When creating Jira tickets, epics, or breaking down work, use the jira-ticket-writer agent
