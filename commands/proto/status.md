# Prototype Status

Display comprehensive status for the current prototype.

## Instructions

1. **Detect prototype location**
   - Check if in a prototype directory (has `.prototype-config.json`)
   - If not, list available prototypes in `~/s/prototypes/`
   - Allow user to specify prototype name as argument

2. **Load and display basic information**
   - Prototype name and creation date
   - Scope: new service, modifying services, or both
   - List of affected PE services
   - Directory structure overview

3. **Show repository status**
   - **Services being modified** (`services/`):
     - List each service with git status
     - Show uncommitted changes
     - Highlight any unpushed commits
   - **Reference repositories** (`references/`):
     - List with purposes
     - Note these are read-only

4. **Display planning status**
   - Planning completion status
   - Number of epics and tasks defined
   - Services affected by plan
   - Any cross-cutting concerns identified

5. **Git status summary**
   - Summary of changes across all service repos
   - Show which services have uncommitted changes
   - Recent commits (last 5) per service if requested

6. **Provide actionable next steps**
   - If not planned: Suggest `/proto:plan`
   - If services have changes: Remind about testing in PE
   - If new service: Suggest integration planning
   - Highlight any services with uncommitted work

Format output clearly with sections, using color for git status where appropriate.