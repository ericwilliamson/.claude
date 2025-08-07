# Setup Prototype

Initialize a new prototype project: **$ARGUMENTS**

## Instructions

1. **Determine prototype scope**
   - Ask user: "Are you creating a new service or modifying existing PE services? (new/modify/both)"
   - This determines the initial directory structure

2. **Create base structure**
   - Create directory at `~/s/prototypes/$ARGUMENTS`
   - Create base directories: always create `references/` and `services/`
   - No git init at prototype root - each service is its own repo
   - Create `.prototype-config.json` for metadata

3. **Set up services**
   - For existing services to modify:
     - Ask: "Which PE services will you be modifying? (comma-separated)"
     - Clone each from `git@github.com:puppetlabs/` to `services/` directory
     - For each cloned service:
       - Ensure on `main` branch
       - Create feature branch: `git checkout -b prototype/$ARGUMENTS`
       - This follows company branching strategy (never work on main)
   - For new services:
     - Ask: "What's the name of your new service?"
     - Create directory in `services/[service-name]`
     - Run `git init` inside that service directory
     - Create initial `main` branch and commit
     - Create feature branch: `git checkout -b prototype/$ARGUMENTS`
     - Create initial service structure (README, .gitignore, etc.)

4. **Add reference repositories**
   - Ask: "Which repositories do you need for reference/context? (comma-separated, or 'none')"
   - Clone each from `git@github.com:puppetlabs/` to `references/` directory
   - These are read-only for understanding existing code

5. **Configure prototype**
   - Update `.prototype-config.json` with:
     - Services (both new and existing)
     - Reference repos and their purposes  
     - Scope information (new_service, modifying_services, cross_cutting)
   - Create README.md in prototype root with overview
   - Create CLAUDE.md with:
     - Clear explanation of directory structure
     - Git workflow instructions
     - Common pitfalls to avoid
   - For new services: make initial commit within each service repo
   - Display summary and suggest next step: `/proto:plan`

6. **CLAUDE.md content should include**
   - **CRITICAL**: No git repo at prototype root - only in service directories
   - Each service in `services/` is its own git repository
   - All git commands must be run INSIDE the specific service directory
   - Example commands showing correct usage:
     ```bash
     # CORRECT - run git commands inside service directory
     cd services/puppet-server
     git add .
     git commit -m "(maint) Update auth logic [prototype]"
     
     # WRONG - never run git commands at prototype root
     cd ~/s/prototypes/my-prototype
     git init  # DO NOT DO THIS
     ```
   - Reference repos are read-only - no git operations needed
   - Feature branch naming: `prototype/[prototype-name]`