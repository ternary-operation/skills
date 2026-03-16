---
name: prd-to-issues
description: Break a PRD into independently-grabbable Linear issues using vertical slices (tracer bullets)
---

# PRD to Linear Issues

Break a PRD into independently-grabbable Linear issues using vertical slices (tracer bullets). Leverages the Linear MCP to manage the full lifecycle — from reading the PRD to creating issues with proper blocking relations, labels, priority, and project/cycle assignment.

## When to use

Use this skill when you have a completed PRD and need to create a comprehensive set of Linear issues that break down the work into deliverable vertical slices. Each slice should cut through all integration layers end-to-end.

## Instructions

### 1. Locate the PRD

Ask the user how the PRD is stored. It can be:

- **A Linear document** — fetch it with \`mcp_linear-mcp_get_document\` using its ID or slug.
- **A Linear issue** — fetch it with \`mcp_linear-mcp_get_issue\` using its identifier (e.g. \`ENG-42\`). Also fetch comments with \`mcp_linear-mcp_list_comments\` to capture any follow-up decisions.
- **A local file or pasted text** — read it directly.

Read and internalize the full PRD content, including any embedded images (use \`mcp_linear-mcp_extract_images\` if the PRD contains diagrams or screenshots).

### 2. Resolve Linear context

Before exploring the codebase, gather the Linear workspace context you will need:

1. **Team** — ask the user which team these issues belong to, or use \`mcp_linear-mcp_list_teams\` to discover available teams.
2. **Project** — ask if these issues should be added to an existing Linear project (use \`mcp_linear-mcp_list_projects\` to search) or if a new project should be created.
3. **Labels** — use \`mcp_linear-mcp_list_issue_labels\` to find relevant labels (e.g. \`feature\`, \`backend\`, \`frontend\`).
4. **Cycle** — ask if issues should be assigned to a cycle. Use \`mcp_linear-mcp_list_cycles\` to show the current/next cycle.
5. **Priority** — confirm the default priority for the batch (0=None, 1=Urgent, 2=High, 3=Normal, 4=Low).
6. **Status workflow** — use \`mcp_linear-mcp_list_issue_statuses\` to understand the team workflow states.

### 3. Explore the codebase

Read the key modules and integration layers referenced in the PRD. Identify:

- The distinct integration layers the feature touches (e.g. DB/schema, API/backend, UI, tests, config)
- Existing patterns for similar features
- Natural seams where work can be parallelized
- Estimated complexity per layer to inform issue sizing

### 4. Draft vertical slices

Break the PRD into **tracer bullet** issues. Each issue is a thin vertical slice that cuts through ALL integration layers end-to-end, NOT a horizontal slice of one layer.

<vertical-slice-rules>
- Each slice delivers a narrow but COMPLETE path through every layer (schema, API, UI, tests)
- A completed slice is demoable or verifiable on its own
- Prefer many thin slices over few thick ones
- The first slice should be the simplest possible end-to-end path (the \"hello world\" tracer bullet)
- Later slices add breadth: edge cases, additional user stories, polish
- Assign an estimate to each slice if the team uses estimates
- Tag each slice with the appropriate labels from the team label set
</vertical-slice-rules>

### 5. Quiz the user

Present the proposed breakdown as a numbered list. For each slice, show:

- **Title**: short descriptive name
- **Layers touched**: which integration layers this slice cuts through
- **Blocked by**: which other slices (if any) must complete first
- **User stories covered**: which user stories from the PRD this addresses
- **Priority**: proposed priority level
- **Labels**: proposed labels
- **Estimate**: proposed estimate (a number from 0 to 5)

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the dependency relationships correct?
- Should any slices be merged or split further?
- Is the ordering right for the first tracer bullet?
- Are there any slices missing?
- Should any issues be assigned to specific people?
- Do the priorities and labels look right?
- Are the estimates reasonable?

Iterate until the user approves the breakdown.

### 6. Create Linear issues

Create issues in dependency order (blockers first) so you can wire up proper blocking relations using real issue IDs.

For each approved slice, use \`mcp_linear-mcp_create_issue\` with the following parameters:

| Parameter     | Value                                                              |
| ------------- | ------------------------------------------------------------------ |
| \`title\`       | Short descriptive name of the slice                                |
| \`team\`        | The team resolved in step 2                                        |
| \`description\` | Use the issue body template below (markdown)                       |
| \`project\`     | The project resolved in step 2 (if any)                            |
| \`labels\`      | Labels identified per-slice                                        |
| \`priority\`    | Priority agreed with the user                                      |
| \`blockedBy\`   | Array of issue identifiers this slice depends on                   |
| \`parentId\`    | The PRD issue ID if the PRD lives as a Linear issue (sub-issues)   |
| \`cycle\`       | The cycle resolved in step 2 (if any)                              |
| \`estimate\`    | The estimate agreed with the user (if applicable)                  |

<issue-template>
## Parent PRD

Link to the PRD document or parent issue identifier.

## What to build

A concise description of this vertical slice. Describe the end-to-end behavior, not layer-by-layer implementation. Reference specific sections of the parent PRD rather than duplicating content.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

## User stories addressed

Reference by number from the parent PRD:

- User story 3
- User story 7
</issue-template>

> **Note:** Do NOT include a \"Blocked by\" section in the description. Blocking relations are encoded structurally via the \`blockedBy\` parameter in \`mcp_linear-mcp_create_issue\`, which Linear displays natively in the UI.

> **Note:** Set the status of all created issues to the "Backlog" state to avoid prematurely moving work into an active cycle. Linear does have the \`estimate\` field please attach the estimate there instead of including it in the description.

### 7. Post-creation wiring

After all issues are created:

1. **Add a comment to the PRD** (if the PRD is a Linear issue) using \`mcp_linear-mcp_create_comment\` with a summary table linking to all created issues.
2. **Create or update a project** (if requested) using \`mcp_linear-mcp_save_project\` to ensure all issues roll up correctly.
3. **Print a summary table** for the user:

\`\`\`
| Identifier | Title                  | Blocked by | Priority | Status |
|------------|------------------------|------------|----------|--------|
| ENG-101    | Basic widget creation  | None       | High     | Ready  |
| ENG-102    | Widget listing         | ENG-101    | Normal   | Blocked|
| ENG-103    | Widget deletion        | ENG-101    | Normal   | Blocked|
\`\`\`

Do NOT modify or close the parent PRD issue/document.

### 8. Optional: Create an implementation roadmap document

If the breakdown is complex (6+ issues), offer to create a Linear document using \`mcp_linear-mcp_create_document\` attached to the project. This document should serve as an implementation roadmap — linking all the issues in dependency order with a brief narrative explaining the build sequence and rationale for the chosen slice boundaries.