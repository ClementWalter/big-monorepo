# Big Monorepo

Main repository gathering the core components of the project.

See also [side-repo](https://github.com/ClementWalter/side-repo) for the Side component, kept separate for independent release cycles.

## Project Management

We use **GitHub Projects** as our single source of truth for project management.

### Structure

- **Issues** represent work items (features, bugs, tech debt)
- **Parent/child relationships** via sub-issues define scope hierarchy
- **Milestones** group issues into releases (v1.0, v1.1, v2.0)
- **Iterations** define sprint cycles (2-week cadence)

### Fields

| Field | Source | Purpose |
|-------|--------|---------|
| Status | GitHub Project | Workflow state (Todo → In Progress → Done) |
| Priority | GitHub Project | P0-P3 ranking |
| Iteration | GitHub Project | Sprint assignment |
| Milestone | Issue | Release target |
| Labels | Issue | Qualitative tags only (bug, tech-debt, security, performance, ux, accessibility) |

### What we avoid

- No labels for workflow (epic, blocked, in-progress) — use sub-issues and project status
- No labels for priority — use project priority field
- No external tools — everything in GitHub

### Blocking dependencies

Documented in issue descriptions with `Blocked by #X` / `Blocks #Y` references.

