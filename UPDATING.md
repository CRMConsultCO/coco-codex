# Updating the Codex

Any COCO Systems Claude project (00 Hub, 01 Clients, 02 Engineering) may update this repo. Every change follows these steps, so all three projects stay on the same page.

## Read first
- `STATE.md`: money, lead counts, follow-ups due, quests, the menu mirror, and recent notes, as plain text. Read it before any work that touches leads, quests, or money. Raw link: https://raw.githubusercontent.com/CRMConsultCO/coco-codex/main/STATE.md
- `CHANGELOG.md`: what changed, when, and which project changed it.

## Who changes what
- Side quests and notes: any project, with Coco's yes. 02 adds build items; 01 adds client delivery items; the Hub adds the rest.
- The menu mirror (`inv`): only from `Offerings_and_Pricing.md` in the Hub, after a decision-log entry.
- Leads and money: Coco works them on the live page. They reach this repo through the Friday export (QUEST → Log → Export, then commit `xp-log.json`). Never overwrite `xp-log.json` with an older copy.

## Steps
1. Get Coco's yes. This repo is public, and a push goes live on GitHub Pages within a minute or two.
2. `git pull` (or clone fresh).
3. Edit only the `const CODEX = {...}` data block in `index.html`. Keep it valid JSON. **Add new side quests at the end of `quests.side` and never reorder or delete them**: check-offs are saved in each browser by position.
4. `python3 tools/build_state.py` to refresh STATE.md.
5. `python3 tools/check.py`. It clicks every tab and item and must report 0 errors.
6. Add one line to the top of `CHANGELOG.md`: `YYYY-MM-DD · project · what changed`.
7. Commit, push, and confirm the live page serves the change.
8. If the change came from a decision, end the chat with a handoff note for the Hub's decision log.

## Never put here
This repo is public. No client contact details or private client notes (those live in `client-roster.md` in the Hub project), and no passwords, API keys, tokens, or card numbers.

Lead notes stay in Notion. Keep `notes` empty (`""`) on every lead in `index.html` and `xp-log.json`, and clear any typed notes from an export before you commit it.
