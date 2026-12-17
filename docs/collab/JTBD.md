# Mindle collaboration (MarkCollab) — Job to be done

> **Executive summary.** More and more team documents are Markdown files in git or a shared drive:
> specs, plans, READMEs, and the drafts AI agents write. But reviewing them means copying text into
> a chat, a Google Doc or a pull request, where the comments drift away from the words they're
> about. Mindle's collaboration layer turns its highlights and notes into a review surface that
> lives next to the file. Threaded comments anchored to the passage, with author, status,
> assignee, labels and reactions, are shared through the same drive or repo as the document, with
> no accounts or backend. AI agents join the same threads over MCP.

Naik Labs' contribution to [Mindle](../../README.md), a native macOS Markdown reader created by
GitHub user nonatofabio. This document covers the collaboration layer on the `collab/*` branches
only.

| | |
|---|---|
| **Status** | Built on `collab/v3-integrated` (v2.2.0-collab onwards); MarkCollab v3 schema migration in progress |
| **Last reviewed** | 2026-12-17 |
| **PR/FAQ** | [PRFAQ.md](PRFAQ.md) |

## The job

**When** a Markdown document needs review from teammates or an AI agent, **I want to** comment
on the exact passage and track each comment to done, right where the document lives, **so I
can** finish the document without moving it into another tool or losing the discussion.

## Who hires it

- **Primary:** small teams who write in Markdown on a shared drive or in git (product, research,
  engineering), and people iterating on documents with AI agents.
- **Also:** anyone who reads long Markdown and wants their notes kept.
- **Not for:** teams that already live in Google Docs or Notion and want real-time co-editing.

## What they do today

| Today they… | Why it falls short |
|---|---|
| Paste into Google Docs for comments | The doc forks from the source; comments never make it back |
| Review in a pull request | Line-based, not prose-friendly; non-developers are shut out |
| Discuss in Slack or chat | Comments lose their anchor; nothing is tracked to done |
| Ask an agent in a chat window | The agent sees a copy; the conversation isn't in the file |

## Struggling moments

- "Which paragraph did you mean?" in a thread about a spec.
- A review with twenty comments and no way to see which are resolved.
- Wanting the agent to address *this* sentence, and having to paste it into a chat.

## What "done" looks like

- **Functional:** every comment anchored to its passage, with a thread, an owner and a status;
  teammates and agents see the same threads from the same files.
- **Emotional:** "The review lives with the doc, and I know what's left."
- **Signal:** annotations resolved per document; documents reviewed without leaving Mindle;
  agent replies in threads.

## How the collaboration layer does the job

1. **Comments in a sidecar, not a server.** Status, assignee, labels, reactions and a
   collaborator registry live in the `.mindle.json` sidecar next to the `.md` file, shared over
   iCloud, Dropbox or git. Old sidecars still open.
2. **Built for review.** Resolve and reopen, assign, label (question, blocker, nit, todo,
   suggestion), react, and see each author's highlights in their own colour.
3. **Agents are collaborators.** MCP tools let an agent resolve, assign, react and read the
   collaborator list, so it works through the same threads as people.

## Marketing kit

| | |
|---|---|
| **Tagline** | Review Markdown where it lives |
| **One-liner** | Threaded, trackable comments on Markdown files, shared with teammates and AI agents through the file itself. |
| **Elevator pitch** | Mindle is a calm place to read Markdown. Its collaboration layer makes it a place to review it too: comment on a passage, assign it, label it, resolve it. The comments travel with the file on your shared drive or in git, with no accounts or server, and AI agents can join the thread. |
| **Message pillars** | 1. Comments anchored to the words. 2. Track every comment to done. 3. Teammates and agents in the same thread, no backend. |
| **Proof points** | Sidecar format compatible with older files; collaborator-coloured highlights; resolve, assign, label and react MCP tools. |
| **Problem line** | "Your spec is in Markdown. Your review is in five other places." |
| **Search keywords** | Markdown review tool, comment on Markdown files, Markdown annotations Mac, AI agent document review |
