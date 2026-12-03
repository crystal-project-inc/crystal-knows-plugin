---
name: invitation-updates
description: Report who has and hasn't completed their Crystal Assessments across the user's guides and programs, then offer to send reminders to the people still outstanding. Use when the user asks for invitation updates, assessment completion status, who hasn't taken their assessment yet, or wants to nudge or remind people. Sends nothing without the user confirming who gets a reminder.
---

# Invitation Updates

Pull every guide's (and program's) assessment invitations, report how many
people have completed what was asked of them, list who is still outstanding,
and offer to email reminders to the people the user picks.

## When to use

Trigger on requests like "invitation updates", "who hasn't taken their
assessment?", "how are my invites doing?", "what's outstanding on my guides?",
"remind everyone who hasn't finished", or the `/invitation-updates` command.

If the user names one guide or program ("how's the Q3 onboarding guide
going?"), run the same procedure for just that one.

## Prerequisites

This skill needs the **Crystal Assessments MCP tools**. Their names may carry a
server prefix (e.g. `mcp__crystal-assessments__list_guides`); match on the
suffix:

| Tool | Used for |
| --- | --- |
| `list_guides` | every guide in the workspace |
| `get_guide_invite_status` | per guide: each person's needed assessments and whether each is `completed`, `invited` or `not_invited`, plus `lastInvitedAt` / `lastEmailedAt` |
| `list_programs`, `get_program` | programs and their people's invite state (Pro and Max plans only) |
| `send_invite` | emails one person a link to their unfinished assessments |

If `list_guides` or `get_guide_invite_status` isn't available, tell the user to
install the `crystal-assessments` plugin, or connect the Crystal Assessments
connector in claude.ai (URL `https://assessments.crystalknows.com/api/mcp`), and
sign in. Then stop.

## Procedure

### 1. Collect the guides

Call `list_guides` with `limit: 100`, paging with `offset` until you have
`total` guides. Skip guides whose `status` is `draft` unless the user asked
about drafts: a draft's people may not have been invited yet by design.

If there are more than 30 guides, ask before fetching them all:

> You have N guides. Check all of them, or only ones created in the last 90
> days?

### 2. Collect invite status

For each guide, call `get_guide_invite_status` with its `id`. For each person
returned, keep: `id`, `name`, `email`, the guide's `id` and `title`, each
assessment's `key` and `state`, and `lastEmailedAt`.

A person is **complete** for a guide when every assessment the guide needs from
them is `completed`. Otherwise they are **outstanding** for that guide, and the
assessments not yet `completed` are what they still owe:
- `invited`: they were sent a link and haven't finished.
- `not_invited`: they have never been asked for it.

Then call `list_programs`. If it succeeds and returns programs, call
`get_program` for each and add a program section to the report from its
`people` (their invite state) and `summary`. If programs aren't available on
the plan, skip them without comment.

### 3. Report

If there is nothing to report, say so in one line and stop. Don't ask about
reminders when nobody is outstanding:
- no ready guides and no programs: "You have no finished guides or programs
  yet" (mention any drafts by count, since their people may not be invited yet);
- everyone complete: "All N people have completed everything their guides ask
  for."

Count each person once across the workspace (match on `id`, falling back to
lowercase `email`). Lead with the overall picture, then the detail:

1. **Overall:** `X of Y people (Z%) have completed everything asked of them;
   W are outstanding.` Note how many outstanding people were never invited
   versus invited and haven't finished.
2. **By guide:** one row per guide: title, people, completed, outstanding,
   % complete. Sort with the most outstanding first. Leave out guides that are
   100% complete and say how many there were.
3. **Outstanding people:** one row per person: name, email, the guide(s) they
   owe assessments for, what they still owe (e.g. "DISC, Big Five"), invited or
   never invited, and when they were last emailed ("3 days ago", "never").
   Sort the longest-waiting first.
4. **Programs**, if any: the same overall line and outstanding list per
   program.

Keep it scannable: tables, no paragraph per person. If more than 25 people are
outstanding, show the 25 who have waited longest and say how many more there
are.

### 4. Offer reminders

Ask which reminders to send. Offer concrete choices, not an open question:

> Want me to send reminders?
> 1. Everyone outstanding (N people)
> 2. Only people invited more than 7 days ago (N people)
> 3. Only people never invited (N people)
> 4. Let me pick
> 5. No reminders

Flag anyone emailed in the last 3 days. Recommend leaving them out unless the
user insists, so nobody gets two emails in a few days.

Before sending anything, list exactly who will get an email and wait for the
user to confirm that list. Never send a reminder the user hasn't confirmed.

### 5. Send

For each confirmed person, call `send_invite` once:
- outstanding on **one** guide: `profileId` = their `id`, `guideId` = that
  guide's `id`, so the email asks for what that guide needs;
- outstanding on **several** guides: `profileId` only, with no `guideId`, so
  they get one email covering everything they haven't finished.

Never call `send_invite` twice for the same person in one run.

### 6. Confirm

Report what happened: how many were sent, and anyone `skipped` with the reason
the tool returned (e.g. nothing left to take). If any call failed, list those
people so the user can retry.

## Notes

- This skill reads invitations and sends reminders only. It doesn't add people
  to guides, create guides, or change join links.
- Dates from the tools are ISO timestamps; show them as relative days.
- If a guide or program comes back as not found, skip it and mention it at the
  end: the user may not have access to it.
