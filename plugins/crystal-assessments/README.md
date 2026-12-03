# Crystal Assessments — Claude Code Plugin

Run common [Crystal Assessments](https://assessments.crystalknows.com) workflows
from Claude, through the Crystal Assessments MCP server.

## What's inside

- **Crystal Assessments MCP server** (`crystal-assessments`): your guides,
  programs, people, invitations and join links. Connects to
  `https://assessments.crystalknows.com/api/mcp` over OAuth.
- **`invitation-updates` skill**: reports who has and hasn't completed their
  assessments across your guides and programs, then offers to send reminders to
  the people you pick.

## Install

```
/plugin marketplace add crystal-project-inc/crystal-knows-plugin
/plugin install crystal-assessments@crystal-knows-marketplace
```

On first use of an Assessments tool, Claude Code opens the Crystal Assessments
sign-in in your browser. Choose which areas Claude may read and change there;
you can change it later under **Settings → Connected tools** in Crystal
Assessments.

### claude.ai

In **Settings → Connectors**, add a custom connector with the URL
`https://assessments.crystalknows.com/api/mcp` and sign in. Then upload
`skills/invitation-updates` as a skill under **Settings → Capabilities → Skills**.

## Using invitation-updates

Ask *"invitation updates"*, *"who hasn't taken their assessment yet?"*, or run:

```
/crystal-assessments:invitation-updates
```

The skill:

1. Lists your guides (and programs, on Pro and Max plans).
2. Reads each one's invitation status: who has completed what the guide needs,
   who was invited and hasn't finished, and who was never invited.
3. Reports the overall completion rate, completion by guide, and the outstanding
   people, longest-waiting first.
4. Offers reminders: everyone outstanding, only people invited over a week ago,
   only people never invited, or people you pick. It shows the exact list and
   waits for you to confirm.
5. Sends one email per confirmed person and reports what was sent or skipped.

Nothing is emailed until you confirm who gets a reminder.
