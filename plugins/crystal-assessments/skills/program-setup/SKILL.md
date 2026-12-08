---
name: program-setup
description: Set up a Crystal Assessments program from a short description: a Team Workshop, One-on-ones for a manager and their reports, Hiring interviews, or Onboarding for a new hire. Picks the template, finds or adds each person, previews the guides and credits for free, then builds it on confirmation. Also shows the Crystal Timeline and moves its start date when asked. Asks before anything that uses a credit or sends an email.
---

# Program Setup

Turn a description ("set up one-on-ones for me and my four reports", "run a team
workshop for the design team", "onboard Priya onto the platform team") into a
Crystal Assessments program: the right template, the right people in each role,
a free preview of the guides and credits, and the build.

## When to use

Trigger on requests like "set up a program", "start one-on-ones with my team",
"run a team workshop", "set up hiring interviews for these candidates", "onboard
our new hire", or the `/program-setup` command. For a single guide rather than a
program, use the `group-guide` skill instead.

## Prerequisites

Needs the **Crystal Assessments MCP tools** (names may carry a server prefix;
match on the suffix): `preview_program`, `create_program`, `get_program`,
`list_programs`, `list_profiles`, `add_profile`, `send_invite`, and for the
timeline `get_timeline`, `set_timeline_start`, `update_timeline_step`.

If they aren't available, tell the user to install the `crystal-assessments`
plugin, or connect the Crystal Assessments connector in claude.ai (URL
`https://assessments.crystalknows.com/api/mcp`), and sign in. Then stop.

Programs and the timeline need a **Pro or Max** plan. If `preview_program` or
`get_timeline` says they aren't available, tell the user and stop.

## Costs and emails

Never do one of these without the user saying yes to that specific action:
- `add_profile` uses **one people credit** per new person.
- `send_invite` **emails** the person.
- `create_program` uses **guide credits** (and people credits, if the preview
  says so). It sends no email.
- `update_timeline_step` with `run` can **email the whole team** or **use
  credits**, depending on the step.

`preview_program`, `get_program`, `list_programs` and `get_timeline` are free and
send nothing.

## Procedure

### 1. Understand the program

From the user's message, collect who is involved and what for. Ask one short
question if the people or the purpose are missing.

### 2. Pick the template

| Situation | Template | Roles (people) |
| --- | --- | --- |
| A team working session or workshop | `kickoff` (Team Workshop) | `team`: 2 or more |
| A manager's one-on-ones with their reports | `one-on-ones` | `manager`: exactly 1; `people`: 1 or more |
| Interviewing candidates | `candidates` (Hiring interviews) | `candidates`: 1 or more; `interviewers`: any |
| Bringing a new hire onto a team | `onboarding` | `newHire`: exactly 1; `manager`: exactly 1; `team`: any |

Take the template list and role limits from the `preview_program` /
`create_program` tool descriptions if they differ from this table. Propose the
template in one line with the reason, and let the user change it.

### 3. Find each person

For each person, call `list_profiles` with their name or email as `search`.
- **One match:** use it.
- **Several matches:** show name and email for each and ask which.
- **No match:** collect their email. If anyone needs adding, ask once for all of
  them with the cost ("Adding Priya and Sam uses 2 people credits. Add them?"),
  then call `add_profile` with `sendInvite: false` for each.
- **"Me" / the user:** search for the user's own name or email; if they aren't on
  the roster, add them like anyone else.

Put each person's profile `id` under their role id, e.g.
`{"manager": ["cpart_…"], "people": ["cpart_…", "cpart_…"]}`. Ask only about
roles you can't tell from what the user said.

### 4. Preview (free)

Call `preview_program` with the template, a clear title (e.g. "Design team ·
One-on-ones") and the people. Show the user:
- each guide it would create, and whether it is **ready now** (its people have
  results) or **waiting** on someone's results. The preview gives guide titles
  only, so say who each is for from the roles: e.g. One-on-ones makes one
  Relationship Playbook per report, plus a Leading with Personality guide for
  the manager and a Group Dynamics guide for the whole team;
- the credits it would use (`credits.guides`, `credits.participants`) against
  their balance. Quote these numbers as they are: they can be lower than the
  number of guides, because a program reuses a matching guide that already
  exists (e.g. a Relationship Playbook for the same two people) instead of
  charging for a new one;
- any `warnings`, `errors` or `notEnoughCredits`, in plain words.

If there are `errors`, explain what to change (usually a role with too few or
too many people), fix it with the user, and preview again. If `notEnoughCredits`
is set, say how many more they'd need and stop.

Keep the returned `programId` and `credits` for step 6. If the people or
template change, preview again and use the new `programId` and `credits`.

### 5. Invite anyone missing results

If some guides are waiting on people's results, list who is missing what. Offer
to invite the people who have **not been emailed in the last 3 days** (check with
`list_profiles`, which shows when each person was invited). After the user
confirms who, call `send_invite` with each person's `profileId`, once per
person. Their guides start once they finish; the program can be built now
either way.

### 6. Build

Ask before building:

> Build "Design team · One-on-ones"? It creates 6 guides and uses 5 guide
> credits (from the preview). 4 start generating now; the other 2 wait for
> Lee's results.

On yes, call `create_program` with the same `template`, `title` and `people` as
the preview, plus its `programId` and `credits` as `expectedCredits`. Retrying
with the same `programId` never builds twice, so it is safe to retry after an
error.

If it's refused because the credits changed since the preview, preview again,
show the new numbers, and ask again.

### 7. Confirm

Give the program's link, then call `get_program` and summarize: its guides and
where each stands (generating, waiting on results, ready), and who still needs
to take their assessments. Point the user to the `invitation-updates` skill to
follow up on stragglers later.

## Crystal Timeline (only when the user asks)

The Crystal Timeline is the workspace's year-long rollout plan (announce,
launch, reminders, team session, one-on-ones, and so on). It is set up in the
app at `/timeline`; this skill doesn't create one. If `get_timeline` returns no
timeline ("Timeline not found"), say the workspace has no timeline yet and send
the user to `https://assessments.crystalknows.com/timeline` to set one up.

- **Show it:** call `get_timeline` and summarize the current step, what's next
  with its planned date, and overall progress.
- **Move the launch date:** call `set_timeline_start` with the new date
  (`YYYY-MM-DD`) after the user confirms. It re-plans every upcoming step; done
  steps don't move.
- **Change a step:** `update_timeline_step` with a step id from `get_timeline`.
  `done`, `skip`, `undo` and `skip-to` only change the plan. `run` performs the
  step's action, which can email the whole team (launch, reminders, framework
  invites) or create guides that use credits. Before `run`, say exactly what
  the step will do and who it reaches, offer `sendOn` to schedule it for a
  date, and wait for an explicit yes.

## Notes

- Don't add people the user didn't name, and don't put anyone in two roles.
- To rename a program later, use `rename_program`.
- To check on existing programs, `list_programs` shows each one's people and
  progress, and `get_program` gives the detail.
