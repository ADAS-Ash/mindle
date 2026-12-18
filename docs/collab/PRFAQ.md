# Mindle collaboration (MarkCollab) — PR/FAQ

> **Working-backwards draft, not for publication.** Written as if the collaboration layer has
> shipped in a Mindle release, to test the job in [JTBD.md](JTBD.md). Customer quotes are
> illustrative composites, not real people. Edit the quotes, and agree any announcement with
> Mindle's maintainer, before any of this is reused.

## Press release

### Mindle makes Markdown reviewable: comments that live with the file

#### Teams and their AI agents can now comment on, assign and resolve passages in any Markdown document, shared through the drive or repo it already lives in

**UK, launch day** — Mindle, the native macOS reader for Markdown, today gained team
collaboration. Anyone reading a Markdown file in Mindle can comment on a passage, reply in a
thread, assign the comment to a teammate, label it and mark it resolved. The comments are saved
next to the document, so everyone who opens the same file from a shared drive or git repo sees
the same review, with no accounts and no server.

**The problem.** Specs, plans and the drafts AI agents write increasingly live as Markdown in git
or shared folders. Reviewing them still means pasting into Google Docs, squeezing prose comments
into a pull request, or discussing in chat, where comments lose the passage they're about and
nobody can tell what's been dealt with.

**The solution.** Mindle's highlights and notes become a full review surface. Each comment shows
its author, in their own highlight colour, plus a status (open, resolved, won't fix), an assignee
and labels such as question, blocker or nit. Everything is stored in the document's `.mindle.json`
sidecar, which travels with the file over iCloud, Dropbox or git. AI agents connected over MCP can
read the threads, reply, assign, react and resolve, just like a teammate.

"Our documents already live in folders and repos. The review should too," said Ash Naik, Naik
Labs, who built the collaboration layer. "Highlight the sentence, say what's wrong, and know when
it's done, whether a person or an agent fixes it."

**How it works.**

1. Open the Markdown file from your shared folder or repo in Mindle and set your name.
2. Select a passage and press ⌘⇧K to comment; reply, assign, label or resolve from the card.
3. Teammates open the same file and see the same threads; agents work through them over MCP.

"Our product spec went through three rounds of review without leaving the repo, and the agent
cleared half the nits before we'd finished coffee," said a product lead at a small software team
(illustrative).

**Getting started.** Update Mindle, open any `.md` file on a shared drive or in a repo, and start
commenting. Existing annotation files open as before.

## FAQ

### Customer FAQ

**Q: Do my teammates need accounts?**
No. Anyone who can open the file and its sidecar from the shared drive or repo can see and add
comments. Identity is a name and colour you set in Mindle.

**Q: Is it real-time like Google Docs?**
No. Changes appear when the shared folder or repo syncs. It's built for review, not
simultaneous editing.

**Q: Will my old annotations still work?**
Yes. Older sidecars open as before; the new fields are optional.

**Q: How do agents join in?**
Through Mindle's MCP server: agents can read threads, reply, resolve, assign and react.

**Q: Does it send my documents anywhere?**
No. Mindle has no backend and no telemetry; the only network call is the opt-in update check.

### Internal FAQ

**Q: Why build this, and why now?**
AI agents now write and revise a large share of team documents as Markdown, and Mindle already
had anchored annotations and MCP. Adding ownership and status turns personal notes into a shared
review loop for people and agents alike.

**Q: What does it cost to run?**
Nothing. There's no server; the shared drive or repo does the syncing.

**Q: How will we know it's working?**
Comments resolved per document, multi-author sidecars, and agent replies in threads.

**Q: What are the biggest risks?**
Concurrent edits to the same sidecar from two machines; anchors breaking when the text changes
underneath a comment (a known limitation); and the collaboration work diverging from upstream
Mindle. The MarkCollab v3 schema (aligned with W3C text-quote selectors) addresses anchoring and
portability.

**Q: What are we deliberately not doing?**
Accounts, a sync server, real-time co-editing, and editing the Markdown itself. Mindle stays a
reader.

**Q: What has to be true for this to work?**
The sidecar format has to merge cleanly when two people comment at once, and upstream Mindle has
to want collaboration in the core product, or MarkCollab has to stand alone as an open format
other tools can read.
