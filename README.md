# SmartPrime

SmartPrime is a personal productivity app for planning tasks around energy, priority, and time. This repository packages the production SmartPrime remote MCP server for Cursor and Grok Bot.

- MCP endpoint: `https://mcp.smartprime.app/mcp`
- Homepage: [https://smartprime.app](https://smartprime.app)
- Privacy Policy: [https://smartprime.app/privacy](https://smartprime.app/privacy)
- Support: [https://smartprime.app/support](https://smartprime.app/support)
- Terms: [https://smartprime.app/terms](https://smartprime.app/terms)

The server requires OAuth. An unauthenticated request to the MCP endpoint returns HTTP 401. After the plugin is installed, sign in with your SmartPrime account when the client asks you to connect.

## Setup

1. Install this plugin from the Cursor / Grok Bot Marketplace once it is listed, or add the remote server URL `https://mcp.smartprime.app/mcp` in the client's MCP configuration.
2. Complete the SmartPrime OAuth sign-in.
3. Ask the assistant to use SmartPrime, for example to list today's tasks or draft a Magic Plan.

This repository is the plugin package only. It does not host the MCP server.

## Capabilities

Tools below are the tools registered by the production `smartprime-mcp` server.

### Read

| Tool | What it does |
| --- | --- |
| `get_me` | Return the signed-in SmartPrime user. |
| `get_energy_today` | Return today's energy tank. |
| `list_tasks` | List tasks. |
| `get_task` | Get one task by id. |
| `get_magic_plan` | Get a Magic Plan. Optional filters: `maxMinutes`, `energyLevel` (`LOW`, `MEDIUM`, `HIGH`), `groupId`, `groupIds`, `context`. |
| `get_magic_plan_v2` | Get a Magic Plan (v2), with the same optional filters. |
| `list_magic_plan_sessions` | List Magic Plan sessions. Optional `before` and `limit`. |
| `get_magic_plan_session` | Get one Magic Plan session by `sessionId`. |
| `list_pending_reviews` | List pending task reviews. |
| `get_review_queue` | Get the review queue. Optional `limit`. |
| `list_groups` | List groups. Optional `includeArchived`. |
| `get_dashboard` | Return the dashboard. |
| `get_analytics_history` | Return analytics history. Optional `from` and `to`. |
| `get_daily_tasks` | Return tasks for a given `date`. |
| `get_latest_insight` | Return the latest insight. |
| `list_notifications` | List notifications. Optional `before` and `limit`. |

### Write

Write tools are non-destructive.

| Tool | What it does |
| --- | --- |
| `create_task` | Create a task. Requires `title` and `groupId`. Optional fields include description, energy, estimate, urgency, importance, and assignee. |
| `update_task` | Update a task by id, including status (`TODO`, `DONE`, `ARCHIVED`), focus, and recurrence. |
| `complete_task` | Mark a task complete. |
| `uncomplete_task` | Mark a completed task as not complete. |
| `archive_task` | Archive a task. |
| `unarchive_task` | Restore an archived task. |
| `review_task` | Review a task with action `CONFIRM`, `SKIP`, or `EDIT`. |
| `create_group` | Create a group. Requires `name`. |
| `update_group` | Update a group, including archive state. |
| `mark_notification_read` | Mark one notification as read. |
| `mark_all_notifications_read` | Mark all notifications as read. |

## License

MIT. See [LICENSE](LICENSE).
