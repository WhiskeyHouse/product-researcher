# Linear Integration Reference

How to push research and roadmap outputs into Linear as structured work items. This phase turns strategy into execution.

## Prerequisites

Linear tools must be available. The key tools you'll use:

| Action | Tool | Key Parameters |
|--------|------|---------------|
| List teams | `list_teams` | — |
| List initiatives | `list_initiatives` | `includeProjects: true` |
| List projects | `list_projects` | `team`, `initiative`, `state` |
| List issues | `list_issues` | `project`, `state`, `priority` |
| Create/update initiative | `save_initiative` | `name`, `status`, `description` |
| Create/update project | `save_project` | `name`, `addTeams`, `priority`, `startDate`, `targetDate` |
| Create/update issue | `save_issue` | `title`, `team`, `project`, `estimate`, `priority`, `description` |
| Add milestone | `save_milestone` | `project`, `name`, `targetDate` |
| Create document | `create_document` | `title`, `content`, `project` |
| List statuses | `list_issue_statuses` | `team` |

## Before Creating Anything

1. **Read the current state.** List existing initiatives and projects. The research may map to work that already exists in Linear — don't duplicate it.
2. **Identify the right team(s).** List teams and understand which team owns which domain.
3. **Check the status taxonomy.** List issue statuses for the relevant team so you create issues with valid statuses.
4. **Confirm with the user.** Present a summary of what you plan to create and ask for approval.

## Mapping Roadmap to Linear Hierarchy

The roadmap maps to Linear's hierarchy like this:

```
Research Theme           → Initiative (strategic goal)
  Roadmap Item (Now/Next)  → Project (scoped deliverable)
    Feature Spec             → Document (attached to project)
    Work Breakdown           → Issues (individual tasks)
    Key Milestones           → Milestones (checkpoints within project)
  Roadmap Item (Later)     → Document or backlog Project
```

### Initiatives
Create or reuse an Initiative for each major research theme or strategic direction. Initiatives in Linear represent high-level goals that span multiple projects.

- Use a clear, outcome-oriented name: "Close competitive gap in collaboration features" not "Q2 features"
- Write a description that summarizes the competitive rationale — why this matters
- Set `status` to `planned` for new initiatives

### Projects (Now and Next items)
Each prioritized roadmap item becomes a Project:

- **Name**: The feature or capability name from the roadmap
- **Description**: Include the problem statement, goals, and competitive context from the spec. Link back to the full research if saved as a document.
- **Priority**: Map roadmap priority → Linear priority (1=Urgent, 2=High, 3=Normal, 4=Low). Now items are typically priority 2 (High). Next items are typically priority 3 (Normal).
- **Dates**: Set `startDate` and `targetDate` based on the roadmap timeline
- **Teams**: Assign to the appropriate team(s)

### Issues (for Now items with specs)
Break each spec's requirements into issues:

- **Must-Have (P0) requirements** → Individual issues with priority 1 or 2
- **Nice-to-Have (P1) requirements** → Individual issues with priority 3
- **Each user story** can become an issue, or group related stories into a single issue

For each issue:
- **Title**: Clear, actionable. "Add CSV export to reports dashboard" not "CSV export"
- **Description**: Include the acceptance criteria from the spec. Use markdown checkboxes.
- **Estimate**: Use the team's existing estimate scale (check recent issues for the convention — typically 1/2/3/5/8 fibonacci points or S/M/L t-shirt sizes)
- **Labels**: Use existing labels where possible. Check `list_issue_labels` before creating new ones.

### Milestones
For larger projects, create milestones at natural checkpoints:

- **Alpha/MVP**: Core functionality working end-to-end
- **Beta**: Feature-complete, ready for testing
- **Launch**: Polished, documented, ready for users

Set `targetDate` on each milestone.

### Documents
Save research artifacts as Linear Documents:

- **Competitive Brief** → Document attached to the relevant initiative
- **Feature Specs** → Documents attached to their respective projects
- **Ideation Report** → Document attached to the initiative

Use markdown formatting — Linear renders it natively.

## Batch Creation Strategy

When creating multiple items, work top-down:

1. Create the Initiative first (you need its ID for projects)
2. Create Projects under the Initiative (you need project IDs for issues)
3. Create Milestones within Projects
4. Create Issues within Projects, assigned to milestones where appropriate
5. Create Documents and attach to projects/initiatives

Present a running summary as you create: "Created initiative 'X' → Created project 'Y' under it → Created 12 issues..."

## Confirmation Protocol

Before any batch creation, present a summary table:

```
I'll create the following in Linear:

Initiative: [Name]
├── Project: [Name] (Now, High priority, Q2 target)
│   ├── 8 issues (5 P0, 3 P1)
│   ├── 2 milestones (Alpha: Apr 15, Beta: May 30)
│   └── 1 document (Feature Spec)
├── Project: [Name] (Next, Normal priority, Q3 target)
│   └── 3 placeholder issues
└── Document: Competitive Brief

Shall I proceed?
```

## Tips

- **Don't over-create.** It's better to start with fewer, well-written issues than to flood the backlog. The team can break things down further during sprint planning.
- **Use descriptions generously.** Link back to the research rationale in issue descriptions. Engineers make better decisions when they understand the "why."
- **Match existing conventions.** Look at how existing issues are written in the workspace — estimate scales, label usage, description format. Match the style.
- **Later items are documents, not issues.** Moonshot ideas shouldn't clutter the active backlog. Save them as documents that can be referenced when the time comes.
- **Dates are commitments.** Only set target dates you're reasonably confident about. A missing date is better than a wrong date.
