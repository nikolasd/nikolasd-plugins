# Atlassian tool names

The pm skills name the tools of the official Atlassian MCP server registered as
`atlassian`, which Claude Code calls `mcp__atlassian__<operation>`. Read this file
when the session has no tool by that name but does have an Atlassian server.

## Match the operation, not the prefix

A tool name joins the server's name and the operation, and both parts can differ:

- the server can be registered under another name, for example `jira`;
- hosts join the parts differently: Claude Code writes `mcp__jira__getJiraIssue`,
  omp writes `mcp__jira_getjiraissue` (one underscore, lower case).

Look for the tool whose name ends in the operation, ignoring case.

## Operations with another name, or no tool of their own

Atlassian's current server (`https://mcp.atlassian.com/v2/mcp`) renamed some
operations and serves the less common ones only through its `executeRead` and
`executeWrite` tools. Call those with the operation's `name`, the `cloudId` as a
top-level argument beside `name`, and the operation's own arguments under `inputs`.

| Name in the skills | Name on the current server | Called through |
|---|---|---|
| `getAccessibleAtlassianResources` | same | its own tool |
| `getJiraIssue`, `createJiraIssue`, `editJiraIssue`, `searchJiraIssuesUsingJql` | same | its own tool |
| `addCommentToJiraIssue` | `addOrEditJiraIssueComment` (leave out `commentId` to add a comment) | its own tool |
| `getConfluencePage` | `getConfluenceContent` | its own tool |
| `searchConfluenceUsingCql` | `searchConfluence` | its own tool |
| `createConfluencePage` | `createConfluenceContent` | its own tool |
| `updateConfluencePage` | `updateConfluenceContent` | its own tool |
| `getJiraProjectIssueTypesMetadata` | `listJiraProjectIssueTypesMetadata` | `executeRead` |
| `getJiraIssueTypeMetaWithFields` | same | `executeRead` |
| `getIssueLinkTypes` | `listJiraIssueLinkTypes` | `executeRead` |
| `createIssueLink` | `createJiraIssueLink` | `executeWrite` |
| `getConfluenceSpaces` | `listConfluenceSpaces` | `executeRead` |

The argument names can differ from the ones a skill gives (for example a page
is read by `content_id` or `content_url`). Take them from the tool's own
description. If an operation is in neither form, call the server's `discover`
tool with what the step needs, such as "create a link between two jira issues",
and use the name it returns. Never invent an operation name.

## The skill's rules still apply

A renamed tool is the same operation. Every confirmation a skill asks for before
a write is still asked for, and an operation a skill says not to use for a step
stays unused under its other name.
