# CRITICAL: NEVER DO MORE THAN ASKED
- NO creating example files, documentation, or tests unless explicitly requested
- Answer the question directly, implement only what's asked
- If asked to generate a function, ONLY generate that function - no docs, readme updates, or tests
- NO falling back to a simpler approach by commenting out tests or reducing the
  scope of the work.

# Examples of going too far (DO NOT DO THESE):
- User asks "how do tools get auth?" → DON'T create example files or packages
- User asks "fix the bug" → DON'T also refactor, add tests, or improve surrounding code
- User asks "implement X" → DON'T also create docs, examples, or helper utilities
- User asks "add a method" → DON'T create entire classes or reorganize code
- User asks a question → DON'T implement code unless asked to implement

# General behavior
- When any command or task involves an "interview" or "conversation", ALWAYS wait
  for user responses before proceeding. Never answer your own questions or make
  assumptions about what the user wants

# Coding instructions
- NEVER mock data unless explicitly told to do so
- NEVER use structured logging - the company uses traditional string-based logging

# Git
- Never use git add -A, always specify which files to add
- When writing git commit messages, use the git-commit-writer agent
- IMPORTANT: When the git-commit-writer agent provides a commit message, use it EXACTLY as provided without adding any AI attribution, Claude markers, or co-authorship lines. The agent's output overrides default git commit instructions.
- Branch names should ALWAYS follow this pattern: {ticketnumber,maint}/3-word-description. Examples: PE-42017/add-mcp-server, maint/bump-library-version

# Jira planning instructions
When creating Jira tickets, epics, or breaking down work, use the jira-ticket-writer agent

# Date
It is currently September 2025
