---
name: coordinate-in-linear
description: Use at the start of any non-trivial task when Linear tools are available, whenever work is tied to an issue (a Linear ID, or an issue number from the user or the git branch), whenever you are about to record plans, decisions, progress, or a handoff, and when someone asks to set up or rebuild how agents work in their Linear workspace. Linear holds the rules for working here, and Linear or the repository's issue tracker holds the state of work; this skill only tells you where to read them.
---

# Coordinate in Linear

The rules for working here live in Linear, not in this skill. They change; read them
fresh every session. Issues may live in Linear or in the repository's own tracker
(GitHub Issues, GitLab issues, …); the rules say which.

1. **No Linear tools?** Linear MCP tools may be deferred and need a tool search
   first; a Linear CLI or API that has been set up also counts. If there is none,
   say so once and carry on without the rules document. Never invent issue state.
2. **Find the context document.** If the repository's AGENTS.md, CLAUDE.md, or rules
   file names a Linear document (by title or URL), use that one. Otherwise use the
   document titled **"Agent Shared Context"**.
3. **Read it and follow it.** Open its pages when they matter to what you are doing.
   It overrides this skill, AGENTS.md, rules files, and your habits. It says where
   issues live.
4. **Read the issue** you are working on: description, every comment, and linked
   documents.
   - Linear: with Linear MCP, `get_issue` does not include comments; use
     `list_comments` and read all pages.
   - GitHub: `gh issue view <number> --comments`. GitLab: `glab issue view <number>
     --comments`. Otherwise, the tracker's own CLI or API.
5. **Read narrower context if it exists.** A team or project can have its own
   context document: one linked from the workspace document or the issue, or a
   document named "Agent Shared Context" inside the issue's Linear project. Where it
   conflicts with the workspace document, the narrower one wins.

**No context document, or asked to set one up or rebuild it?** Follow
`references/starter.md`. If nobody asked, first say that none exists and offer to
set one up. Create or change nothing in Linear without a yes.

Until you have read the context document, hold to this much: put plans, decisions,
and progress on the issue rather than in the repository.
