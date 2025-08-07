# Commit Prototype Changes

Smart git commits across prototype services following best practices for atomic commits.

## Instructions

1. **Analyze changes for commit sizing**
   - Scan all directories in `services/` for uncommitted changes
   - For each service with changes:
     - Run `git diff --stat` to check size
     - Analyze the type of changes (business logic vs boilerplate)
     - If > 200 lines of business logic, suggest breaking into smaller commits
     - Group related changes that form atomic units
   - List services and suggest commit strategy

2. **Invoke git-commit-writer persona**
   - Use Task tool with subagent_type="git-commit-writer"
   - Provide:
     - The specific changes to commit
     - Service context and prototype goals
     - Request atomic commit strategy if changes are large
   - Git-commit-writer will:
     - Use ticket references (PE-XXXXX) if available
     - Use (maint) prefix for maintenance/prototype work
     - Append [prototype] tag to identify prototype commits

3. **Commit size guidelines**
   - **Atomic commits**: Each commit should represent one logical change
   - **Size guidance** (flexible, not hard rules):
     - Focus on ~200 lines of **business logic**
     - Data models, POJOs, boilerplate don't count toward limit
     - Documentation, configs, and generated code are excluded
     - Judge by complexity, not just line count
   - **Examples of acceptable larger commits**:
     - Adding Java POJOs/data models (even if 500+ lines)
     - Generated code or API stubs
     - Large documentation updates
     - Configuration files or schemas
   - **Breaking up complex changes**:
     - First: Format/style fixes
     - Second: Refactoring existing code  
     - Third: New functionality
     - Fourth: Tests for new functionality

4. **Commit workflow per service**
   - Show git-commit-writer's recommendations
   - If changes are too large:
     - Use `git add -p` for interactive staging
     - Create multiple smaller commits
   - Generate commit messages using ticket style or (maint)
   - Examples:
     - `(maint) Format auth module code [prototype]`
     - `(maint) Extract auth validation logic [prototype]`  
     - `(PE-12345) Add OAuth2 middleware [prototype]`
     - `(PE-12345) Add auth middleware tests [prototype]`

5. **Cross-service coordination**
   - When changes span multiple services:
     - Commit each service separately
     - Reference related commits in messages
     - Track relationships in `.prototype-config.json`
   - Ensure each service's commits are independently reviewable

Always ensure commits are on the feature branch and follow the principle: "Each commit should be a logical, atomic change that could be reverted independently."