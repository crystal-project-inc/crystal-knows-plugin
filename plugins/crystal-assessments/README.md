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
- **`group-guide` skill**: builds a guide for a group from a short description:
  picks the guide type, finds or adds each person, assigns roles, checks who
  still needs to take their assessments, and generates it.
- **`program-setup` skill**: sets up a program (Team Workshop, One-on-ones,
  Hiring interviews, Onboarding) from a short description: previews its guides
  and credits for free, then builds it. Also shows the Crystal Timeline and
  moves its start date when asked.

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

## Using group-guide

Describe the group, e.g. *"make a guide for my product team: Ana, who I lead,
plus Ben and Cara, who keep clashing"*, or run:

```
/crystal-assessments:group-guide
```

The skill:

1. Picks the guide type from your description (Group Dynamics, Onboarding,
   Conflict, Relationship, Meeting, Big Five Group Dynamics) and lets you change it.
2. Finds each person on your roster by name or email, asks when there's more
   than one match, and offers to add anyone missing (one people credit each).
3. Assigns roles (Leader, New Team Member, Mediator, …) and asks about any it
   can't tell.
4. Creates the guide as a private draft. That's free and emails no one.
5. Checks who still needs to take the assessments the guide uses, and offers to
   invite them, generate now without them (people with no DISC result are left
   out), or wait.
6. Generates the guide when you confirm (one guide credit) and gives you its link.

It asks before anything that uses a credit or sends an email.

## Using program-setup

Describe the program, e.g. *"set up one-on-ones for me and my four reports"* or
*"onboard Priya onto the platform team"*, or run:

```
/crystal-assessments:program-setup
```

The skill:

1. Picks the template (Team Workshop, One-on-ones, Hiring interviews, Onboarding)
   and lets you change it.
2. Finds each person on your roster, offers to add anyone missing (one people
   credit each), and puts them in the template's roles.
3. Previews the program for free: the guides it would create, which are ready
   now and which wait on someone's results, and the credits it would use
   against your balance.
4. Offers to invite people who are missing results.
5. Builds the program when you confirm (guide credits; no email) and summarizes
   where each guide stands.

Programs and the Crystal Timeline need a Pro or Max plan. Ask about the timeline
to see where it stands or move its launch date; the skill runs a timeline step
(which can email your whole team) only after you confirm exactly what it does.
