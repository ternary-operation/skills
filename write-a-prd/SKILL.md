---
name: write-a-prd
description: Create a comprehensive PRD through structured discovery, planning, and documentation
---

# write-a-prd

Create a detailed Product Requirements Document (PRD) by conducting structured discovery interviews, exploring the codebase, defining modules, and documenting the solution with user stories, implementation decisions, and testing strategy.

## When to use

Use this skill when you need to create a comprehensive PRD for a new feature or significant change. This involves gathering detailed requirements, understanding the problem domain, designing the solution architecture, and documenting it in a structured format.

## Instructions
You should go through the steps below. You may skip steps if you don't consider them necessary.

1. Ask the user for a long, detailed description of the problem they want to solve and any potential ideas for solutions.

2. Explore the repo to verify their assertions and understand the current state of the codebase.

3. Interview the user relentlessly about every aspect of this plan until you reach a shared understanding. Walk down each branch of the design tree, resolving dependencies between decisions one-by-one.

4. Sketch out the major modules you will need to build or modify to complete the implementation. Actively look for opportunities to extract deep modules that can be tested in isolation.

A deep module (as opposed to a shallow module) is one which encapsulates a lot of functionality in a simple, testable interface which rarely changes.

Check with the user that these modules match their expectations. Check with the user which modules they want tests written for.

5. Once you have a complete understanding of the problem and solution, write the PRD using the template below.

6. Ask the user how to publish the PRD in Linear:

   - **As a Linear issue** — use \`mcp_linear-mcp_create_issue\` to create the PRD as an issue in the appropriate team. Ask which team to use (or discover teams via \`mcp_linear-mcp_list_teams\`). Set a label like \`prd\` or \`spec\` if one exists (check via \`mcp_linear-mcp_list_issue_labels\`). Set priority as agreed with the user.
   - **As a Linear document** — use \`mcp_linear-mcp_create_document\` to create a standalone document, optionally attached to a project.

   After creation, confirm the identifier/link with the user.

<prd-template>

## Problem Statement

The problem that the user is facing, from the user perspective.

## Solution

The solution to the problem, from the user perspective.

## User Stories

A LONG, numbered list of user stories. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

This list of user stories should be extremely extensive and cover all aspects of the feature.

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

## Testing Decisions

A list of testing decisions that were made. Include:

- A description of what makes a good test (only test external behavior, not implementation details)
- Which modules will be tested
- Prior art for the tests (i.e. similar types of tests in the codebase)

## Out of Scope

A description of the things that are out of scope for this PRD.

## Further Notes

Any further notes about the feature.

</prd-template>