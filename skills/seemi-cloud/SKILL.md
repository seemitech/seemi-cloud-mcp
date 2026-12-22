---
name: seemi-cloud
description: Create and manage Seemi Cloud databases (PostgreSQL, MySQL, Redis, RabbitMQ) and S3-compatible storage with the Seemi Cloud MCP server. Use when the user mentions Seemi or Seemi Cloud, or wants to create, connect to, back up, restore, undeploy or delete a resource there.
---

# Seemi Cloud

Use the tools of the `seemi-cloud` MCP server. The full, current guide is at https://cloudportal.seemi.net/agents.md.

## Before the first call

The user signs in with Microsoft or Google when the MCP client connects. New users can create their organization and accept the terms in that same window. If the client can't open a sign-in window, the user can create an API key in the portal instead (see the guide). Never ask for the user's password.

## Create a database or service

1. Call `list_plans` and pick a plan. Tell the user the price and region before creating a paid one.
2. Call `create_resource` with the plan and a name.
3. Call `get_activity` until it reports `succeeded`. Wait `poll_after_seconds` between calls.
4. Call `get_resource` with `include_connection=true`.
5. Write the connection settings to an uncommitted `.env` file.

## Create S3 storage

1. Call `list_plans` with `type="s3"`, then `create_resource`.
2. Call `get_activity` until it reports `succeeded`.
3. Call `create_storage_key`. The secret is shown only once, so save it to `.env` straight away.

## Back up and restore

- Back up now: `create_backup`.
- Restore the newest backup: `restore_backup`.
- Restore a specific backup: call `list_backups`, then `restore_backup` with that `backup_id`.
- Reset to empty: `restore_backup` with `backup_id="initial"`.
- Bring back an undeployed resource: `restore_backup`.

## Rules

- Follow the `next_step` in each result. If a call fails, follow `error.fix`.
- Get a clear yes from the user in this conversation before calling `restore_backup`, `undeploy_resource`, `delete_resource` or `reset_database_password`. Only then set `user_confirmed=true`. Say what will be changed or lost.
- `delete_resource` also deletes the backups. If the user only wants to stop paying for a while, suggest `undeploy_resource`, which keeps them.
- Keep passwords and keys out of source code, logs, commits and chat messages.
- If a permission is missing, tell the user which one to add. Don't look for a workaround.
- Free databases run in cycles that the user can extend in the portal. Report the dates in `free_plan_schedule` instead of guessing.
