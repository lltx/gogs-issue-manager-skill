---
name: gogs-issue-manager
description: Manage Gogs repository issues - list, close, and comment on issues. Use this skill when the user mentions Gogs issues, wants to view/check/list issues, close/resolve issues, add comments to issues, or perform any Gogs issue management tasks. Also trigger when the user references a Gogs repository URL or talks about issue tracking in a Gogs context.
---

# Gogs Issue Manager

This skill helps you manage issues in Gogs repositories through the Gogs API.

## What This Skill Does

- **List issues**: View all issues in a repository with filtering options
- **Close issues**: Mark specific issues as closed
- **Comment on issues**: Add comments to existing issues

## Prerequisites

Before using this skill, ensure the `GOGS_TOKEN` environment variable is set:

- `GOGS_TOKEN`: Personal access token for Gogs API authentication

You can check if it's set with:
```bash
echo $GOGS_TOKEN
```

If not set, ask the user to provide it or set it in their shell profile.

**Note**: This skill is configured for `https://git.pig4cloud.com` Gogs instance.

## API Authentication

All Gogs API requests require authentication using a personal access token. Include it in the Authorization header:

```bash
Authorization: token YOUR_ACCESS_TOKEN
```

## Core Operations

### 1. List Issues

**Endpoint**: `GET /api/v1/repos/{owner}/{repo}/issues`

**Purpose**: Retrieve all issues for a specific repository.

**Query Parameters**:
- `state`: Filter by state (`open`, `closed`, or `all`). Default: `open`
- `page`: Page number for pagination. Default: `1`

**Example**:
```bash
curl -H "Authorization: token $GOGS_TOKEN" \
  "https://git.pig4cloud.com/api/v1/repos/pig/pigx/issues?state=open"
```

**Output Format**: Present issues in a readable table format showing:
- Issue number (#)
- Title
- State (open/closed)
- Created date
- Number of comments

### 2. Close an Issue

**Endpoint**: `PATCH /api/v1/repos/{owner}/{repo}/issues/{index}`

**Purpose**: Close a specific issue by changing its state to "closed".

**Request Body**:
```json
{
  "state": "closed"
}
```

**Example**:
```bash
curl -X PATCH \
  -H "Authorization: token $GOGS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"state":"closed"}' \
  "https://git.pig4cloud.com/api/v1/repos/pig/pigx/issues/123"
```

**Confirmation**: After closing, confirm the action and show the updated issue state.

### 3. Comment on an Issue

**Endpoint**: `POST /api/v1/repos/{owner}/{repo}/issues/{index}/comments`

**Purpose**: Add a comment to an existing issue.

**Request Body**:
```json
{
  "body": "Your comment text here"
}
```

**Example**:
```bash
curl -X POST \
  -H "Authorization: token $GOGS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"body":"This issue has been resolved"}' \
  "https://git.pig4cloud.com/api/v1/repos/pig/pigx/issues/123/comments"
```

**Confirmation**: After commenting, confirm the comment was added successfully.

## Workflow Guidelines

### When listing issues:
1. Parse the repository from the user's request (owner/repo format)
2. Determine the desired state filter (open, closed, or all)
3. Make the API call
4. Format the response as a readable table
5. If there are many issues, mention pagination options

### When closing an issue:
1. Confirm you have the issue number
2. Parse the repository information
3. Make the PATCH request to update the state
4. Verify the response and confirm closure
5. Optionally suggest adding a closing comment

### When commenting on an issue:
1. Confirm you have the issue number and comment text
2. Parse the repository information
3. Make the POST request with the comment body
4. Verify the response and confirm the comment was added

## Error Handling

Common errors and how to handle them:

- **401 Unauthorized**: Token is missing or invalid. Ask the user to check `GOGS_TOKEN`.
- **404 Not Found**: Repository or issue doesn't exist. Verify the owner/repo/issue number.
- **403 Forbidden**: User doesn't have permission. Check repository access rights.

Always provide clear error messages to the user and suggest corrective actions.

## Parsing Repository Information

When the user provides a Gogs URL like `https://git.pig4cloud.com/pig/pigx/issues`, extract:
- Owner: `pig`
- Repo: `pigx`

When the user provides just "pig/pigx", use the hardcoded base URL `https://git.pig4cloud.com`.

## Response Formatting

Use `jq` to parse JSON responses and format them nicely. For issue lists, create a table like:

```
Issue #  | Title                          | State  | Created    | Comments
---------|--------------------------------|--------|------------|----------
#123     | Fix login bug                  | open   | 2024-03-15 | 3
#122     | Add new feature                | closed | 2024-03-14 | 5
```

## Best Practices

1. **Always verify environment variables** before making API calls
2. **Use jq for JSON parsing** to make responses readable
3. **Provide clear feedback** after each operation
4. **Handle pagination** for repositories with many issues
5. **Suggest related actions** (e.g., after closing an issue, suggest adding a comment)
6. **Validate input** before making API calls (check issue numbers are numeric, etc.)

## Example Interactions

**User**: "Show me all open issues in pig/pigx"
**Action**: List issues with state=open

**User**: "Close issue #123"
**Action**: PATCH request to close the issue

**User**: "Add a comment to issue #123 saying it's fixed"
**Action**: POST request to add the comment

**User**: "What issues are in https://git.pig4cloud.com/pig/pigx/issues"
**Action**: Parse URL, extract owner/repo, list issues
