# COCO.SYS // Codex

Interactive ops tracker for COCO Systems LLC — quests, map, inventory, bestiary, revenue, and the lead tracker. Workflows live in the Manifesto.

Live: https://crmconsultco.github.io/coco-codex/

Daily play: open the QUEST tab, enter today's numbers (asks, warm-ups, replies, quotes, $ collected), and clear the daily and weekly quests to level up. XP rules are in the `QUESTS` block of `index.html`.

Keeping your level: quest numbers save in your browser. QUEST > Log > Export downloads `xp-log.json`; commit it here (replace the file) and the live page loads it on any device. It holds your quest counts plus your lead edits (names included; this repo is public).


t1 (2026-12-17): the Codex is the tracker. MAP leads are editable (status, +1 DM, follow-up, payments, job delivered, notes), MAP > Add lead takes new leads, and MAP > Due lists who to work today. Those buttons count your quest numbers for you. Lead edits save in this browser and export inside xp-log.json. Workflows (the old OPS tab) moved to the Manifesto: https://crmconsultco.github.io/coco-manifesto/ .

Progress (checked side quests + notes) saves locally in whatever browser you open it in — nothing is sent anywhere. Public repo so it's viewable as a page; there's no client-identifying or sensitive data in it.

## For Claude projects (00 Hub, 01 Clients, 02 Engineering)
- Read `STATE.md` first: a plain-text copy of this page's data, refreshed on every push. Raw: https://raw.githubusercontent.com/CRMConsultCO/coco-codex/main/STATE.md
- Change anything by following `UPDATING.md` (pull, edit the data block, `python3 tools/build_state.py`, `python3 tools/check.py`, add a `CHANGELOG.md` line, push with Coco's yes).
- `CHANGELOG.md` shows what changed, when, and which project changed it.
