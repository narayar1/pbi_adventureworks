---
name: pbi-pbip-mcp-operations
description: Safely operate on Power BI semantic models and PBIP/PBIR report artifacts using the connected MCP server.
---

# Power BI PBIP and MCP operations

## Pre-flight
- Confirm the correct PBIP project and open Power BI Desktop instance.
- Confirm the Power BI Modeling MCP server is connected and the EULA environment variable is set.
- Inspect available MCP tools and their schemas. Never invent tool names or arguments.
- Inspect the current model and report artifacts before editing.
- Confirm the project is committed to Git or create a checkpoint.

## Semantic model operations
- Use MCP tools for supported table, relationship, measure, and model metadata operations.
- Read exact object names before issuing changes.
- Create measures in small batches, then inspect their definitions and format strings.
- Do not recreate imported tables or partitions if they already exist.
- Do not modify relationships without validating cardinality, key uniqueness, and filter direction.
- Avoid destructive operations unless explicitly approved.

## Report authoring
- Inspect the existing PBIR report folder and its JSON structure before writing.
- Prefer supported MCP report tools if available. Otherwise modify PBIR only when the schema and version are understood.
- Do not assume PBIR JSON schema from memory; inspect existing report artifacts and project format.
- Keep report page, visual, and semantic references consistent.
- Never write report changes into unrelated model files.

## Git and rollback
- Before a significant change, run `git status`.
- Create a focused commit before report generation if the working tree is clean.
- Review `git diff` after edits.
- Do not commit credentials, local secrets, API keys, or large temporary files.
- Summarize modified paths and provide rollback instructions.

## Completion report
Return:
1. MCP operations performed
2. Model objects added or modified
3. Report pages and visuals created
4. Validation results and benchmark comparisons
5. Known limitations and assumptions
6. Files changed and Git status
