---
name: group-guide
description: Build a Crystal Assessments guide for a group of people from a short description, e.g. "make a guide for my team: Ana, Ben and Cara". Picks the guide type (Group Dynamics, Onboarding, Conflict, Relationship, Meeting), finds or adds each person, assigns roles, checks who still needs to take their assessments, and generates the guide. Asks before anything that uses a credit or sends an email.
---

# Guide for a Group

Turn a description of a group ("my product team: Ana, who I lead, plus Ben and
Cara, who keep clashing") into a Crystal Assessments guide: pick the right
guide type, put the right people in the right roles, make sure their results
are in, and generate it.

## When to use

Trigger on requests like "make a guide for my team", "build a group dynamics
guide for…", "I have a new hire joining…, make an onboarding guide", "help me
with a conflict between…", "prep me for a meeting with…", or the
`/group-guide` command.

For one person ("a deep dive on Ana"), the same steps work with a single-person
type; say so and continue.

## Prerequisites

Needs the **Crystal Assessments MCP tools** (names may carry a server prefix;
match on the suffix): `list_guide_types`, `list_profiles`, `add_profile`,
`create_guide`, `get_guide_invite_status`, `send_invite`, `generate_guide`,
`get_guide`.

If they aren't available, tell the user to install the `crystal-assessments`
plugin, or connect the Crystal Assessments connector in claude.ai (URL
`https://assessments.crystalknows.com/api/mcp`), and sign in. Then stop.

## Costs and emails

Three actions cost something or reach someone. Never do one without the user
saying yes to that specific action:
- `add_profile` uses **one people credit** per new person.
- `send_invite` (or `add_profile` with `sendInvite: true`) **emails** the person.
- `generate_guide` uses **one guide credit**.

Everything else, including creating the draft guide, is free and sends nothing.

## Procedure

### 1. Understand the group

From the user's message, collect: the people (names, and emails if given), how
they relate (who leads, who is new, who is in conflict, who the user is meeting),
and what the guide is for. If the people or the purpose are missing, ask one
short question covering both.

### 2. Pick the guide type

Call `list_guide_types` and choose from the live list (names and roles change;
don't rely on memory). Typical fits:

| Situation | Type |
| --- | --- |
| A team, or how a group works together | Group Dynamics (`group_overview`) |
| Someone new joining an existing team | Onboarding Playbook (`onboarding`) |
| People in conflict | Conflict Playbook (`conflict`) |
| Exactly two people working together | Relationship Playbook (`one_on_one`) |
| An upcoming meeting with people the user doesn't know well | Meeting Playbook (`meeting_prep`) |
| A group, through Big Five only | Big Five Group Dynamics (`big-five-group-dynamics`) |

Check the type's people count (e.g. "exactly 2", "2 or more"). Propose the type
in one line with the reason, and let the user change it:

> I'd make this a **Conflict Playbook** since Ben and Cara keep clashing. OK, or
> would you rather a general Group Dynamics guide?

### 3. Find each person

For each person, call `list_profiles` with their name (or email) as `search`.
- **One match:** use it.
- **Several matches:** show name and email for each and ask which.
- **No match:** they need adding. Collect their email (and name if missing).
- **"Me" / the user:** search for the user's own name or email; if they aren't
  on the roster, treat them as a new person.

If anyone needs adding, ask once for all of them, with the cost:

> Ana and Ben aren't on your roster yet. Adding them uses 2 people credits.
> Add them?

Then call `add_profile` for each with `sendInvite: false`. Invitations are
handled in step 6, once you know what the guide needs.

### 4. Assign roles

Map each person to one of the type's roles from what the user said: the user or
the person who leads is usually `self` (Leader), a new hire `new_member`, the
person mediating a conflict `mediator`, the people the user is meeting
`contact`, everyone else `team_member`. Ask only about roles you can't tell.

### 5. Create the draft

Call `create_guide` with a clear title (e.g. "Product team · Group Dynamics"),
the type, and the people with their roles. This is free and emails no one.

### 6. Check readiness

Call `get_guide_invite_status` for the new guide. Group people by whether each
needed assessment is `completed`, `invited` or `not_invited`.

- **Everyone complete:** go to step 7.
- **Someone missing results:**
  - For a **playbook** (Group Dynamics, Onboarding, Conflict, Relationship,
    Meeting), people without a DISC result are **left out of the guide**, and
    it needs at least 2 people with DISC to be written at all (a Relationship
    playbook needs both). With fewer than 2, generation fails: the guide ends
    in `error` and the credit is refunded, so don't offer generating now.
  - For a **report type** (one with required assessments in
    `list_guide_types`, e.g. Big Five Group Dynamics), generation is refused
    until the required results exist. It refuses before spending a credit.

  Say who is missing what, then offer:

  > Cara hasn't taken DISC yet. Do you want to:
  > 1. Invite Cara now and generate once she's done (I'll leave the guide as a draft)
  > 2. Generate now without Cara: she'd be left out of the guide (uses 1 guide credit)
  > 3. Leave it as a draft for now

  Only offer option 2 for a playbook with at least 2 people who have DISC
  results, and name who would be left out. Never offer it for a report type. For option 1, call `send_invite`
  with the person's `profileId` and the guide's `guideId`, once per person,
  after the user confirms who.

  Word option 1 by their invite state. People who are `invited` were already
  emailed: say when ("invited today", "invited 9 days ago"), and only offer a
  reminder to those invited more than 3 days ago. If everyone missing results
  was invited in the last 3 days, replace option 1 with "Wait for them to
  finish (I'll leave the guide as a draft)".

### 7. Generate

Ask before generating:

> Ready to generate "Product team · Group Dynamics"? It uses 1 guide credit.

On yes, call `generate_guide`. It returns straight away with status
`generating`; writing takes a few minutes. Give the user the guide's URL and
say it will be ready shortly. If they want to wait, check `get_guide` until its
`status` is `ready`, no more than every 30 seconds.

If generation is refused, relay the reason the tool returned (e.g. too few
people, a missing role, results still missing, no credits left) and what would
fix it.

If `get_guide` later shows `status: error`, generation failed after it started
and the credit was refunded. The usual cause is fewer than 2 people with DISC
results; check with `get_guide_invite_status`, tell the user who is missing
DISC, and offer to invite them. The guide can be generated again once they've
finished.

### 8. Wrap up

End with one line: the guide's title, its type, who is in it, and its URL (or
that it is a draft waiting on results, and who it's waiting on).

## Notes

- Guides are created private (only the user can see them). Turn on a share link
  with `update_guide` only if the user asks.
- If the user later says the guide is ready to generate, find it with
  `list_guides` (status `draft`) and continue from step 6.
- Don't add people the user didn't name, and don't put anyone in a guide twice.
