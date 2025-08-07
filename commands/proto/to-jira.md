# Prototype to Jira

Convert prototype requirements and planning into Jira epics and tasks using the jira-planner agent.

## Prerequisites

- Must have completed `/proto/plan` to gather requirements
- `.prototype-config.json` should contain documented scope and requirements
- `planning/requirements.md` should exist with detailed notes

## Instructions

1. **Load prototype context**
   - Read `.prototype-config.json` to understand documented scope
   - Review `planning/requirements.md` for detailed requirements
   - Identify services being modified vs new code being created
   - Note any cross-cutting concerns
   - List reference repositories and their purposes

2. **Prepare for Jira planning**
   - If new service: Focus on functionality, integration points, deployment
   - If modifying services: Understand changes needed per service
   - If cross-cutting: Plan coordination between services
   - Consider PE deployment model (microservices deployed as monolith)

3. **Invoke jira-planner agent**
   - Use Task tool with subagent_type="jira-planner"
   - Provide:
     - Prototype context and scope from requirements gathering
     - Services affected
     - User requirements from interview
   - Request structured output with epics and tasks
   - Ensure output follows user's Jira planning instructions (no time estimates, use agile terminology)

4. **Update prototype configuration**
   - Store planning output in `.prototype-config.json` under "jira_planning" section
   - Track which services are affected by which tasks
   - Note any discovered cross-service dependencies

5. **Generate Jira planning artifacts**
   - Create or update `planning/jira-breakdown.md` with:
     - Epic structure
     - Task breakdown per epic
     - Service-by-service mapping
     - Integration points
     - Testing strategy
   - Display the Jira structure for user review
   - Highlight any coordination needs between teams

Focus on translating the gathered requirements into actionable Jira work items following PE's development practices.