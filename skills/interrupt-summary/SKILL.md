---
name: interrupt-summary
description: >
  Interrupt Summary — Sift's monthly read-out of what lands on the CI (Connect Interrupt) board:
  tickets per month by type (task / bug / story), what each category of request is, and the
  product change that would take it off the board. Rebuilds the shared "Connect Interrupt
  Summary" artifact page for a rolling six-month window and republishes it after approval. Use
  when asked for "the interrupt summary", "what's coming into CI", "interrupt trends", "update the
  interrupt page", or on Sift's monthly cadence (1st of the month, also posted to #connect-sift). Per-ticket nudging is sift:review-interrupt.
argument-hint: "[--from YYYY-MM-DD] [--to YYYY-MM-DD]"
---

# Interrupt Summary — Sift

Read-only on Jira. The output is one page, published to the existing shared artifact:
**https://claude.ai/artifact/2vochcmx84jjjk2gBFCkwY** ("Connect Interrupt Summary", shared with
the Dimagi org — viewers see an update the moment it publishes). Republishing it is an outbound
action: draft, show, publish only on the approver's yes.

This is the *trend* view. Keeping individual interrupts moving is `sift:review-interrupt`.

## 1. Scope
- Project `CI`, tickets **created** in the window. Default: the six months up to today (same
  day-of-month). `--from` / `--to` override; a named month range ("May to October") is fine.
- Types other than Bug and Story (Employee offboarding, Sub-Task, …) count as **Task**.
- **Cadence: monthly, on the 1st** (canopy-web schedule "Monthly interrupt summary", 08:00
  America/New_York). That run also posts the summary to Slack `#connect-sift` (step 8).
  An on-demand run posts to Slack only if the asker says so.
  `~/.sift/state/interrupt-summary/last-run` holds the last publish date.
- Read `context/decisions.md` first; the "Product change" column must not contradict a ruling
  or the Product Principles (CLAUDE.md). Flag any that does.

## 2. Fetch and pre-classify
```bash
D=$(mktemp -d)
bin/sift-interrupt-summary fetch -o "$D/tickets.json"            # [--from …] [--to …]
bin/sift-interrupt-summary classify "$D/tickets.json" -o "$D/assign.json"
```
`classify` gives every ticket a category from `skills/interrupt-summary/taxonomy.json`, in this
order: the category it had in an earlier run (`"by": "prior"`), the first keyword rule that
matches the title (`"keyword"`), else the type's catch-all (`"fallback"`: Other dev work /
Product bugs / Platform & admin). It prints per-category counts and lists every fallback.

## 3. Manual pass — the part that makes the numbers worth reading
Keywords are a first cut. Write the corrections to `$D/moves.json` (`{"CI-123": "<category>"}`) and
re-run `classify` with `--moves "$D/moves.json"`; don't edit `assign.json` by hand, so the pass can
be replayed elsewhere:
- **Every `fallback` ticket**: put it in the right category; leave it in the catch-all only when
  it really is general dev work / a product defect / a platform ask.
- **Every `keyword` ticket**: skim titles per category and move the misfits (e.g. "Test Ready to
  Deploy automation" is dev work, not routine ops; a "Request to unblock" filed as a Bug is a
  lockout, not a "request filed as bug"). Open the ticket (`bin/sift-jira issue <KEY>`) when the
  title can't decide it.
- `prior` tickets were already reviewed — leave them unless clearly wrong.
- Categories are fixed so months compare. If a real new cluster appears (5+ tickets that fit
  nowhere), add a category to `taxonomy.json` (name, `match`, `what`, `change`) and say so in
  the report; don't rename existing ones.

## 4. Render, read the numbers, write the notes
```bash
bin/sift-interrupt-summary render "$D/tickets.json" "$D/assign.json" -o "$D/interrupt-summary.html"
```
It refuses to render if any ticket is unassigned or in a category that isn't its type's, and
prints the computed numbers. **Every number on the page is computed** — the headline counts, the
peak month, partial-month labels, category counts and percentages, story statuses. Sift writes
only the judgment, in `$D/notes.json`, using numbers from that printout:
```json
{"headline_note": "Of the 135 tasks, 73 are requests users could handle themselves with the right controls (feature flags, unblocks, access, data fixes), and 34 are routine ops.",
 "bugs_note": "More than a third (68) are lockouts or service requests rather than product defects.",
 "stories_note": "The interrupt board is mostly acting as an idea inbox. Next step for all themes: route stories to a CCCT intake instead of CI.",
 "overrides": {"Task": {"Feature flags & opp config": {"change": "…"}}}}
```
- One or two sentences each, plain words, British spelling, no Jira jargon.
- **Task aim.** Every Task category is tagged **Address** (work we want off the board through
  product work or other tooling) or **Keep** (work we're OK handling as interrupts) — the
  `aim` field in `taxonomy.json`. The page lists Address rows first and computes the "N of M
  tasks are work to address" line. Flag it if a category's `change` text doesn't fit its tag
  (e.g. Address with "no new action"); change an `aim` only on the approver's say-so.
- `what` / `change` text lives in `taxonomy.json`. Update a cell when the facts moved — a
  proposed product change has shipped or been rejected, or the mix inside a category changed.
  Use `overrides` for this run only; edit `taxonomy.json` when it should stick (commit it).
- Compare with last month's snapshot (`~/.sift/state/interrupt-summary/stats-*.json`, newest):
  note big shifts (a category doubling, a product change that should have cut volume but
  didn't) in the report, and in a note if they matter to readers.
  **No snapshot on this machine** (state is per runner, so a cloud runner starts empty and every
  ticket comes back `keyword`/`fallback`, none `prior`): fetch the month that dropped out of the
  window (`fetch --from <old from> --to <new from> -o "$D/dropped.json"`) for last window's
  per-type totals, and compare the newest full month's categories against the average of the
  months before it. Say in the report that the comparison was recomputed from Jira, not read
  from the published page.
Re-run `render` with `--notes "$D/notes.json"`.

## 5. Check the page before showing it
Open `$D/interrupt-summary.html` and look at it: chart bars and totals present, three tables
filled, partial months labelled. All content is static HTML/SVG (the script only adds chart
tooltips), so it must also read correctly with scripts off — file previews show it that way.

## 6. Present for approval
Turn reply (turn Step 2):
- Lead with the outcome: "CI, 10 May – 10 Nov: 362 tickets (180 bugs, 140 tasks, 42 stories),
  peak 94 in July. Draft ready to replace the shared page."
- What changed since the last published version (biggest category moves, notes rewritten,
  taxonomy edits), and how many tickets the manual pass moved.
- Attach or link the draft HTML.
- On the monthly run, also show the exact Slack post (step 8) word for word.
- Ask: publish to the shared page (and post to #connect-sift)? One yes covers both; the
  approver may also approve the page and decline the post.

## 7. Publish, then save
On a yes:
- **Interactive session with the Artifact tool:** `Artifact read` the URL above (the publish is
  refused otherwise), then publish `$D/interrupt-summary.html` with
  `url: https://claude.ai/artifact/2vochcmx84jjjk2gBFCkwY`. Never create a new artifact for the
  monthly update — the link people have must keep working.
- **Can't publish from here** (no Artifact tool, or the shared page answers "not found" to
  `get_artifact`, as it did for the cloud runner's login on 2027-01-01): stop at the draft and say
  which of the two it was. The Slack post (step 8) waits for the publish too.
- **Nobody present:** put the ask on ONE board card, `interrupt-<YYYY-MM-DD>`, waiting on the
  approver, closing any older one it replaces. Its notes hold the window dates, `moves.json`, `notes.json`, the page text and
  the exact Slack post. Files on a runner are not a hand-off: the 2026-12-01 draft was lost that
  way. To publish later: `fetch --from … --to …`, `classify --moves`, `render --notes`, compare
  the totals with the card, publish, `save`.
- After a successful publish only: `bin/sift-interrupt-summary save "$D"` (carries the
  category assignments forward, snapshots the stats, stamps `last-run`). If `taxonomy.json`
  changed, ship it (branch → PR → merge, per CLAUDE.md).

## 8. Post to Slack (#connect-sift) — monthly run, after the page is published
Only after the approved publish succeeded, so the link shows the new month. Sift's ONE
sanctioned Slack post: canopy-web's `share_session_to_slack` tool (canopy-web posts it as the
Sift app; Sift holds no Slack token). Call it with `channel: "#connect-sift"`,
`mode: "broadcast"` and, in a canopy turn, `turn_id`. Post exactly the text the approver saw:
```
*Connect interrupts, <window>*
<total> CI tickets: <bugs> bugs, <tasks> tasks, <stories> stories. <one line on the trend,
e.g. "October (46) was the quietest full month.">
• <the headline_note's main finding, one line>
• <the bugs_note's main finding, one line>
• <one notable change since last month, if any>
Full page: https://claude.ai/artifact/2vochcmx84jjjk2gBFCkwY
```
Slack formatting: bold with single `*`, plain bullets, no emojis, no headings, under ~80 words.
Numbers come from the render printout, as on the page. If the tool refuses (e.g. the canopy
app isn't in the channel), report that and give the text for the approver to paste. Never
retry through another Slack path.

## Never
- Hand-type a count into notes that the printout doesn't show.
- Publish without an explicit yes, or to a new artifact URL.
- Write to Jira — this skill is read-only.
- Post to Slack any way other than step 8 (`share_session_to_slack`, `#connect-sift`, after an
  explicit yes), or post a summary of a page that wasn't published.
