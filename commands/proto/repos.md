# Manage Prototype Repositories

Add, remove, or update repositories in the current prototype.

## Instructions

1. **Determine repository operation**
   - Ask: "What would you like to do? (add/remove/update/list)"
   - For add: "Is this a service you'll modify or a reference repository?"

2. **Add service to modify**
   - Ask for service name(s) from `git@github.com:puppetlabs/`
   - Clone to `services/` directory
   - Create feature branch: `git checkout -b prototype/[prototype-name]`
   - Ask what changes are planned for this service
   - Update `.prototype-config.json`
   - Create service-specific README if needed

3. **Add reference repository**
   - Ask for repository name(s) from `git@github.com:puppetlabs/`
   - Clone to `references/` directory
   - Ask for purpose (e.g., "API reference", "Pattern examples")
   - Update `.prototype-config.json`

4. **Remove repository**
   - List current repositories grouped by type
   - Confirm removal (warn if service has uncommitted changes)
   - Delete directory
   - Update `.prototype-config.json`

5. **Update repositories**
   - For references: Pull latest from upstream
   - For services: Show git status and suggest commit/stash
   - Update last-updated timestamps

6. **List repositories**
   - **Services** (`services/`):
     - Show with planned changes
     - Include git status summary
   - **References** (`references/`):
     - Show with purposes
     - Note they're read-only
   - Display last update times for all

Always remind users that services are for modification and references are read-only context.