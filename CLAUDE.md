# artificial.nyc

<!-- BEGIN: Second Brain vault pointer (source: X:\Documents\Second Brain\03 Resources\Knowledge\repo-claude-block.md) -->
## Second Brain vault (long-term memory)

Amik's long-term memory for all work is the Obsidian vault at `X:\Documents\Second Brain` (private repo `cryptohaki/second-brain`).

**Do NOT read the vault for general coding questions.** Read it only when the task needs project history, past
decisions, where something lives, or Amik's context. Then read in this order and stop as soon as you have the answer:

1. `X:\Documents\Second Brain\hot.md`: at most 15 lines of active work, last change and open questions.
2. `X:\Documents\Second Brain\index.md`: every hub note and the topic pages under it.
3. The hub note for this repo: `X:\Documents\Second Brain\02 Areas\Health\Health.md` for `health-hub/` (local-only:
   never copy its content into a tracked file). `pocket-brain/` has no hub note yet.
4. Only then the specific topic pages linked from that hub.

- Product Playbook: X:\Documents\Second Brain\03 Resources\Product Playbook\ (moved from Notion 2026-11-13; never edit the Notion copy). When work produces a product lesson, add it to "Principles from practice.md" ending with "(<project>, YYYY-MM-DD)", plus one line in "Learning log.md", then run "C:\Python314\python.exe" "X:\Documents\Second Brain\03 Resources\Knowledge\Scripts\brain.py" lint. Hyphens only, no em dashes.

When a work thread is finished, run `/wrap-up`. It updates one topic page per subject in the vault plus `hot.md`,
runs the vault linter and commits to the vault's `main`. The vault's own rules are in its `CLAUDE.md`: never delete
vault notes, and never edit raw sources.
<!-- END: Second Brain vault pointer -->

## Repo rules

- Static site, plain HTML with no framework and no build step.
- `src/` is the deploy root (`vercel.json` sets outputDirectory to src). Push to main deploys production; branches get previews.
- /privacy must stay live at https://artificial.nyc/privacy at all times: it is the privacy URL in an app's Google OAuth branding.
