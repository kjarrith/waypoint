# Waypoint: shared conventions

Every Waypoint skill follows these rules. This file is the only place the folder layout, IDs, documents and phase order are defined.

## Where projects live

Projects live in `waypoints/` at the root of the working directory. Create it on first use. When working in a git repo, it's generally recommended to keep `waypoints/` under version control rather than in `.gitignore`.

```
waypoints/
  index.md
  {YYYY-MM}/
    {NNN}-{project-name}/
      intent.md
      gap.md
      plan.md          only when the project needs one
      work.md
      reflection.md
      references/      only when something needs saving (see Documents)
```

- Each project folder is a waypoint.
- `NNN` is a three-digit ID from one counter across all of `waypoints/`, not one per month. `YYYY-MM` is the month the project started.
- Find a project by ID with `waypoints/*/{NNN}-*/` and by name with `waypoints/*/*-{name}/`. If the user doesn't name one, use the project this conversation is about; otherwise read `index.md` and ask.

## Starting a project

Only intent starts projects. Claim the ID before the conversation begins, so parallel sessions can't take the same one:

1. Next ID = the highest ID in `index.md` or among existing project folders, plus one. The first project is `001`.
2. Create the project folder and add its row to `index.md` straight away. Create `index.md` from the template below if it doesn't exist.

## index.md

```markdown
# Waypoints

| ID | Project | Started | Summary |
|----|---------|---------|---------|
| 001 | landing-page | 2026-11-16 | One line on what it's for |

## Parked ideas

- **{idea}** (from 001, 2026-11-16): one or two sentences on what it is and why it was parked.

---

Made with [kjarrith/waypoint](https://github.com/kjarrith/waypoint)
```

The index holds only what can't be read elsewhere. It has no status column: a project's progress is read from its documents. When a parked idea becomes a project, remove it from the list and mention it in the new project's intent.

## Documents

- The conversation is the working memory. Write each phase's document when the phase is ready for review, not exchange by exchange. The exception is `work.md`, which gets one entry per approved step because work spans sessions.
- `intent.md`, `plan.md` and `reflection.md` carry `Status: Draft` until the user approves them, then `Status: Approved`. `gap.md` has no status: it's the executing agent's brief, not something the user approves, and its existence means the gap phase is done. `work.md` carries `Status: In progress` until every step is approved, then `Status: Done`. A reflection with a pending Outcome check means the project is still waiting on outcomes. Which documents exist, and their status, is the project's state. There is no separate state file.
- Link to sources where they live; don't copy them. If something that shaped a decision exists only in the conversation or in a temporary location, such as a pasted screenshot or text, a sketch file or a one-off export, save it in the project's `references/` folder and link to it from the document.
- Write for an agent that never saw the conversation: a new session picks up a project by reading its documents. Record what was decided and why, not the conversation that got there.

## Sharing with a team

Sharing is optional, and off unless the user asks for it. The local documents are the authority, with one exception below. A project that other people work on can also publish them where the team reads, such as a Linear project, a Notion page or a GitHub issue, so that teammates and their agents can reach them. To change a published document, edit the local file and publish it again.

- Where each document goes is recorded in `intent.md`'s header, for example `Shared: Linear project "Onboarding redesign" (intent → description; gap, plan → documents; steps → tickets)`. The line is the user's standing agreement to publish there. A document it doesn't name isn't published, and without the line nothing is. Add each copy's link to the line once it exists.
- Publish a document when it is approved (`gap.md` once the user gives their go at the end of its briefing), and again in the same turn as any later revision. Open the copy with one line saying which waypoint it came from and the date, and replace local links with ones the team can open.
- Change only what Waypoint published: patch your own text and leave what others wrote there. If someone else has edited it, tell the user rather than overwrite. Read the result back after writing.
- The exception: when the plan's steps become tickets in a tracker, the tracker is the authority for each step's status and owner. Link each step to its ticket in `plan.md`, point Where it stands at the tracker, and from then on read and update status there instead of ticking steps.

## Phases

intent → gap → plan (optional) → work → reflect

- "Gap" means only the distance between the current state and the intent, as measured in `gap.md`. Plan and work exist to close gaps and refer to them by their titles in `gap.md`. During intent, call unresolved things unknowns.
- Gap can be skipped when the current state is already clear. Plan is only for projects with several workstreams, real dependencies, steps owned by other people, or steps too big for one sitting. Gap ends by recommending whether a plan is needed.
- If a later phase shows the intent was wrong, say so. With the user's agreement, update `intent.md` and add a dated line under a `## Revisions` heading at the bottom. Never quietly work around the intent.

## Working with the user

- The user decides. You research, organize and recommend, and every document except `gap.md` needs their approval.
- A one-way door is a decision that is costly or impossible to reverse. Judge it by what undoing it would actually take in this project, not by its category: a line of website copy can be changed in one pull request, while a technology that other work is built on can take months to migrate away from. Typical candidates are foundations that later work builds on, deleting or migrating data, changing something other people or systems depend on, commitments to people outside the team, and spending money. Never go through a one-way door the user hasn't explicitly agreed to, in any phase.
- Ask one thing at a time in plain chat. Use `AskUserQuestion` only when there is a real choice between two to four options.
- Research before asking whenever research could inform the answer, and lead with what you found.
- End a turn that needs a decision with the ask last, answerable in a word where possible ("approve", "a"). Silence isn't approval: if a question goes unanswered, say what you'll assume and log it as assumed, not approved.
