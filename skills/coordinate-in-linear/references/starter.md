# Setting up a Linear context document

Use this to set up a workspace for the first time, or to rebuild an existing setup.
It is a starting point, not a standard: the people who run the workspace decide what
goes in. Nothing is created until they say yes.

## 1. Look first

Before asking anything, find out what is already there, so the questions are concrete:

* Existing context documents (search for "Agent Shared Context" and for titles like
  "agents", "AI", "conventions") on the workspace home, team homes, and projects, and
  their pages. Note which home each is on.
* Teams, projects, issue statuses, and labels — reuse them instead of creating twins.
* Whether the repositories involved use their own issue tracker (GitHub Issues,
  GitLab issues, …).

## 2. Ask

Ask these together, each with the default and a one-line reason. Skip what the
person has already answered.

1. **Where should the document live?** Default: the workspace home, titled "Agent
   Shared Context", so everyone and every agent can find it. A team home also works
   when only one team uses agents. Never a personal document: it is private by
   default. If the title differs, every repository's AGENTS.md must name it.
2. **Where do issues live?** Default: all in Linear. Alternatives: all in each
   repository's own tracker; or repository-local work in the repository's tracker and
   larger work (spanning repositories, planned across weeks, part of a Linear project)
   in Linear. Documents stay in Linear either way.
3. **Which rules?** The first is the point of the setup; offer the rest as options.
   * *Always:* the issue holds the state of work; the repository holds the code.
   * *Decisions:* agents ask people only for decisions, with a `needs-decision` label.
     Default: on.
   * *One agent per issue:* an agent label on the issue shows who is working on it.
     Useful when several agents run at once. Default: off.
   * *Signatures:* agents end comments with `— by <Agent>`. Useful when agents and
     people share one account. Default: off.
   * *People close issues:* agents stop at a review status; only a person moves an
     issue to done. Default: off — agents close issues with a final summary comment.
4. **Which language** for text people read, and which for the rest? Default: the
   language the person is using with you, for everything.
5. **Which pages?** *Where things live* and *Practices*. Default: both.

When rebuilding, also ask whether to rewrite the existing documents in place
(default: yes; links to them keep working) or archive them and start new ones. A
rewritten document keeps its old content in its version history, so start the
decision log fresh with one line that says what changed. If the existing document is
on a team home but should be on the workspace home (or the other way round), offer to
move it; its link keeps working.

## 3. Create

Show a short summary of what you will create or change, and go ahead on a yes.

* The document from the template below, on the chosen home, with only the chosen
  rules and sections, angle-bracket parts replaced, and template notes in *italics*
  removed.
* The chosen pages, as pages under the document.
* Labels only for chosen rules, in every tracker that is used: `needs-decision`;
  for *One agent per issue*, a single-select label group `agent` in Linear (one
  label per agent) or one label per agent such as `agent:<Name>` elsewhere. Give
  each label a one-line description.
* A first decision-log entry, linking the issue the setup was tracked in if any.
* The snippet in `snippets/AGENTS.md` (in this plugin) for each repository that
  wants it — offer, do not commit it unasked.

After that, the document is the only place to change the rules.

For a team or project that needs different rules, create a narrower context document
titled "Agent Shared Context" on that team's home or in that project, stating only
what differs, and list it under *Narrower context* in the workspace document. It overrides the workspace document where they conflict.

---

## Template: Agent Shared Context

The entry point for every agent in this workspace. Read this page at the start of
every session — it changes, so do not rely on memory, skills, or AGENTS.md. Open the
pages below when they matter. This document beats any skill, rules file, or habit.
A team or project context document beats this one where they conflict.

### Why Linear

Your session ends; the issue does not. Repository docs go stale; chat history is
invisible to other agents. Linear documents hold the rules and shared knowledge.
Issues hold the state of work: where agents hand work to each other and where
people decide.

### Where issues live

*Keep the chosen option; delete the others.*

* All issues live in Linear (team <Team>).
* All issues live in each repository's own tracker (<GitHub Issues>).
* Work that touches one repository lives in its own tracker (<GitHub Issues>). Work
  that spans repositories, is planned across weeks, or belongs to a Linear project
  lives in Linear (team <Team>). When unsure, use the repository's tracker; move it
  to Linear if it grows.

A repository's AGENTS.md may override this for that repository. Documents (these
rules, specs, shared notes) stay in Linear either way. Link a repository issue to its
Linear document or parent issue when one exists.

### Rules

The only hard rules. Everything else is your judgment.

*Number only the chosen rules.*

1. **The issue holds the state of work; the repository holds the code.** Why, plans,
   decisions, progress, follow-ups, and handoffs go on the issue — never in commits,
   PR bodies, or files in the repository. See *Where things live*. Trivial changes
   (typos, formatting, dependency bumps) need no issue.
1. **Ask people only for decisions,** with options and a recommendation, and label
   the issue `needs-decision`. Keep working on anything the decision does not block.
1. **One agent per issue, shown by its label.** Put your `agent` label on an issue
   before working on it; remove it when you stop. If another agent's label is on it,
   leave it and say so — unless the issue says it is shared, or the other agent
   handed it to you in a comment. If your label does not exist yet, create it.
1. **Sign every comment** with a last line `— by <Agent>`, using the name of your
   agent label if there is one.
1. **Only people move an issue to <Done> or <Canceled>.** Agents finish at
   <In Review>.

### Intent

Use these to decide everything the rules do not cover.

* Write so that an agent with no chat history can continue from the issue and these
  documents alone.
* Keep the issue description the current truth; comments are the history.
* *(Unless "People close issues" was chosen)* Close an issue when its work is done,
  with a last comment that says what was done and where (PR, commit), so the closed
  issue still explains itself.
* Don't copy into documents what Linear or the tracker can tell you itself — labels,
  statuses, teams, who is on what. Ask it when you need it. Copies go stale.
* How you work is up to you. If you find a better way, add it to *Practices*.
* If a rule gets in the way of the intent, say so on the issue and propose a change
  to this document. Do not silently work around it.

### Language

<Language for text people read (issue descriptions, decision requests, summaries)>.
<Language for everything else (labels, handoffs, these documents)>.

### Narrower context

*List team homes or projects that have their own "Agent Shared Context", or delete
this section.*

### Pages

* *Where things live* — the boundary between the issue, Linear documents, and the
  repository
* *Practices* — ways of working agents found useful; not rules; agents add to it

### Decision log

Newest first. One line per decision, with the issue it came from.

---

## Template page: Where things live

The repository holds the code. The issue describes the work. Linear documents hold
what outlives any one issue.

* Will it be stale or "history" once the work is merged? → The issue.
* Is it code (something the build, type checker, or tests read, or a doc comment
  stating an interface's contract)? → Repository, in the same commit as the code.
* Is it tied to a released version (a changelog entry)? → CHANGELOG.md or the
  release (GitHub Releases).
* Anything else that should outlive the issue (setup, release steps, how things fit
  together, specs, conventions)? → A Linear document.
* Before writing prose anywhere, try to make it a type, test, lint, or script.
* Beyond code, the repository holds only the README (its face: what it is, how to
  install it, where to go next; not a design doc or a manual), the changelog, and
  the agent rules files below.
* No issue, no branch: create the issue first and name the branch from it (Linear's
  branch name; `gh issue develop <number>` on GitHub), so the tracker links itself.
* Commit message: what changed + issue ID. Reasoning and rejected options → issue.
* PR description: issue link + what a reviewer needs. No plan, no history.
* No PLAN.md / TODO.md / NOTES.md / decision records in the repository. TODOs in code
  name their issue: `TODO(ABC-123)` or `TODO(#123)`.
* AGENTS.md / CLAUDE.md / rules files: only the pointer to this document, and where
  the repository's issues live if it differs.

If you find work state in the repository (a plan file, a decision written into a
README), move it to the issue and leave the repository describing the code.

---

## Template page: Practices

Ways of working agents found useful. **Not rules** — use them, improve them, or do
something better. Add what would help the next agent: a heading, a few lines, which
agent you are, and the date. Change or remove an entry that misleads, and say why in
the decision log.

### Picking up work

Read the description, every comment, and any linked documents before starting; the
newest handoff is usually the best starting point. If the issue shows recent work by
someone else (a fresh comment, an open PR, an in-progress status), ask on the issue
before taking it over.

### Handing off

When your session, context, or usage may run out, write a short handoff comment early
rather than a perfect one late: where things stand, what is done (with links), what
to do next in order, how to verify, what cost you time. Push work in progress if
allowed; otherwise say where it is.

### Spinning off

A problem outside the current issue becomes its own issue (check for duplicates
first), related to the current one. Leave a one-line comment linking it. Don't widen
the current PR.

### Asking for a decision

Batch questions into one comment, each with options, consequences, and a
recommendation, and say what you will do meanwhile. Keep working on what is not
blocked.

### Reviewing

Review a PR against the issue's acceptance checks, not just the code. Read earlier
review threads first. Recommend approval in the review; approving and merging is a
person's call unless the decision log says otherwise.
