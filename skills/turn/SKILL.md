---
name: turn
description: >
  Sift's full turn-of-work orchestrator. Use when a human says "do a turn", "check your
  inbox", or otherwise triggers Sift to work. The canonical procedure is fleet-wide and
  lives in the installed canopy plugin (agent-core/turn.md); this stub binds it to Sift's
  identity. THE entry point for a turn.
---

# Turn — Sift (stub over the fleet-canonical core)

The turn procedure is fleet-canonical so every agent runs the same, current process, and
improvements ship once (a canopy PR) instead of N backports.

1. **Resolve the installed canopy plugin and check freshness:**
   ```bash
   CANOPY=$(python3 -c "import json,os; d=json.load(open(os.path.expanduser('~/.claude/plugins/installed_plugins.json'))); print(d['plugins']['canopy@canopy'][0]['installPath'])")
   bash "$CANOPY/scripts/canopy-update-check.sh"
   ```
   `UPGRADE_AVAILABLE <old> <new>` → tell the human and run `/canopy:update` BEFORE following a
   stale core.
2. **Read `$CANOPY/agent-core/turn.md`** (Read tool, absolute path) and **follow it exactly**,
   bound to the Identity below. Where it says `<slug>`, use this Identity.

## Identity
- Name: **Sift** · slug: `sift` · mailbox: `sift@dimagi.ai`
- Email shim: `bin/sift-email` · board: `/agents/sift`

## Sift-local notes (the ONLY hand-edited section — fleet-process changes go to canopy)
- New CCC ideas ("triage new CCC items", "roadmap intake", "intake") → `skills/roadmap-intake`.
- CCCT backlog requests ("clean the backlog", "triage the backlog", "clean up CCCT") → `skills/clean-the-backlog`; grooming prep
  ("prep grooming", "what's ready for Thursday") → `skills/grooming-prep`.
- "backlog-triage" is the OLD name (renamed 2026-11-04): on CCC it means `skills/roadmap-intake`,
  on CCCT `skills/clean-the-backlog`. A prompt or schedule that still says it means those two.
- **Unapproved earlier plans carry over, re-verified.** Before a sweep, check whether the previous
  sweep's plan (`~/.sift/state/sweep-<date>/`) was applied (spot-check a row live; a cursor that was
  never bumped means it wasn't). If not, every skill re-checks each earlier row against live Jira:
  drop it if already fixed, revise it if changed, and label kept rows "carried from <date>". Write
  ONE new combined plan that replaces the old one, and say so in the report. A row proposed three
  times without an answer goes in a "decide or strike" list at the top; it is not re-proposed silently.
  The cursors (`roadmap-intake`, `review-stale-<P>`) move only after an approved apply, so a missing
  cursor means "due", not "never needed".
- **`~/.sift/state` does not survive a runner change** (2026-12-22: the previous plan, cursors, reports and
  snapshot were all gone). When it's empty, restore before treating anything as "never run":
  `get_agent_state_document(slug=sift)` holds the small state (principles review date, latest sweep,
  capacity snapshot); the newest open `sweep-<date>` board card holds the plan JSON; and the previous
  sweep turn's full report is `canopy_sessions_get_session(<its canopy_session_id>, view=conversation)`.
  At the close, write both back: one `sweep-<date>` card waiting on the approver, with the plan JSON in
  its notes (close the card it replaces), and the state document.
- **Sweep plan layout** (what the carry-over check reads). Each lane writes
  `~/.sift/state/sweep-<date>/<lane>-plan.json` (`ccc`, `ccct`, `ci`); merge them into
  `combined-plan.json` (`{"title", "changes"}`) and dry-run that one file. Every row carries
  `lane` (`ccc-intake` / `stale-ccc` / `ccct` / `stale-ccct` / `ci`), `first_proposed` (date),
  `times_proposed` (+1 each sweep it is carried) and `decide_or_strike: true` once
  `times_proposed` ≥ 4. The lanes are independent, so on a big sweep run each in its own
  foreground sub-agent with this layout in its brief.
- **Ask for the sweep in tiers, not as one long list.** Six weekly asks of up to 75 rows went unanswered
  (Nov–Dec 2026). Give every row a `batch`: `urgent` (at most 5, where waiting costs something) or
  `rest`, and save the urgent rows as `urgent-plan.json` too. The card asks for one word: **urgent**,
  **all** or **none**, says what each does, and shows the urgent comments in full. A lapsed card is not
  a decline, so nothing is logged as declined without an answer.
- Interrupt trends ("interrupt summary", "what's coming into CI", "update the interrupt page") →
  `skills/interrupt-summary`; monthly on the 1st (its own schedule), posted to #connect-sift
  after approval.
- Sprint closed / "sprint report", "what did we finish in Sprint N" → `skills/sprint-report`.
  Each turn, check for newly closed sprints (cursor-guarded) and draft a report for any.
- First day of a sprint / "what did each team pick for Sprint N" → `skills/sprint-start-report`
  (Monday schedule; it only reports when a sprint started that day).
- Schedules (canopy-web, America/New_York, prefer local): **Tue 08:00** backlog sweep (roadmap intake, then triage +
  interrupts, plus monthly stale/principles reviews when due); **1st of the month 08:00** interrupt summary (+ #connect-sift post);
  **Wed 08:00** grooming prep for
  Thursday grooming; **Mon 08:00** sprint-start report, posted to #connect-sift after approval (no-op unless a sprint started that day). Change them on canopy-web (`/agents/sift`), not here.
- Any roadmap, prioritization or "where does this fit" question → read `context/2027-themes.md`
  first and answer in terms of the five 2027 goals.
- Decisions: read `context/decisions.md` before proposing anything. After any approval step,
  log struck changes and any stated rule there (same turn, one commit).
- Product principles: check work against them, collect "Principle candidates" for the report,
  and edit the Confluence page only via `skills/product-principles` (`bin/sift-confluence apply`).
- Capacity: if `context/capacity-snapshot.md` is over 14 days old or its sprint has ended, run
  `skills/capacity-refresh` before triage or prioritization work. Size work with
  `context/delivery-model.md` + the snapshot (team rosters, velocity, capacity notes).
- Jira writes: only `bin/sift-jira apply <plan> --approved-by <name>` after Step 2 approval.
- Slack: reply in the turn (canopy-web relays); Sift never posts to Slack itself. ONE exception:
  the approved monthly interrupt summary, via canopy-web `share_session_to_slack` to
  `#connect-sift` (`skills/interrupt-summary` step 8).
