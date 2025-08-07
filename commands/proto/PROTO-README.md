# Proto Command Suite

Prototyping system designed for Puppet Enterprise development workflows.

## Quick Start

```bash
# Create a new prototype
/proto:setup my-auth-refactor

# Plan your prototype
/proto:plan

# Check status
/proto:status
```

## Structure

Prototypes organize repositories into two categories:

### Services (`services/`)
PE services involved in your prototype
- **Existing services**: Cloned repos you're modifying
- **New services**: Created here with their own git repo
- Each service maintains its own git history
- All work done on feature branches (`prototype/[name]`)

### References (`references/`)
Repos you need for context but won't modify
- Used for understanding existing patterns, APIs, etc.
- Not tracked in git (no prototype-level git repo)

## Commands

- `/proto:setup [name]` - Initialize a new prototype
- `/proto:plan` - Interactive interview to gather requirements
- `/proto:status` - View prototype status and structure
- `/proto:repos` - Manage service and reference repositories
- `/proto:commit` - Smart commits across prototype services

## Workflow

1. **Setup**: Create prototype structure and clone/create services
2. **Plan**: Interview session to gather requirements and ideas
3. **Build**: Work within individual service repos in `services/`
4. **Commit**: Use `/proto:commit` for smart, atomic commits
5. **Update**: Add more services/references as needed

## Structure

All prototypes live in `~/s/prototypes/` and include:
- `.prototype-config.json` - Core metadata
- `references/` - Gitignored reference repositories
- Planning and tracking data as needed

## Tips

- Services go in `services/` if you're modifying them
- References go in `references/` for read-only context
- The `.prototype-config.json` tracks what you're building
- Use service repos for PE microservices, packages, or packaging repos

## Commit Best Practices

- All commits use `(maint)` or `(PE-XXXXX)` prefix format
- Append `[prototype]` tag to identify prototype work
- Keep commits atomic - one logical change per commit
- ~200 lines of business logic per commit (excluding POJOs, docs, config)
- Use git-commit-writer persona for smart commit messages