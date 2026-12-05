# StoryKeeper

**The believability layer for long-form roleplay agents.**

NPCs in AI roleplay keep breaking immersion the same way: they casually
mention the hero's hidden skill, secret plan, or real identity — things
they never witnessed, were never told, and could never infer.

StoryKeeper is a SKILL.md-based system that stops that:

- **Knowledge ledger per NPC** — every fact tagged WITNESSED / TOLD /
  INFERRED, with the in-story date it was learned.
- **Pre-flight check** — four questions the agent runs before any
  important NPC line, so knowledge leaks are rewritten before they ship.
- **Forgetting engine** — minor details decay on an Ebbinghaus curve
  (~58% at 20 minutes → ~21% at 31 days) unless reinforced. Promises,
  wounds, and emotional peaks never fade.
- **Talk profiles** — one per room: user-owned fields the AI never
  overwrites, plus AI-updated situation, mood, and intimacy (±5/turn).
- **Slip protocol** — an agreed correction signal with patch / correct /
  rewind rules.

StoryKeeper is a layer, not an engine: it sits on top of a GM skill
(e.g. agent-rpg), a tavern/RP plugin, or plain chat. Those decide what
happens; StoryKeeper polices who may know what — and what has been
forgotten.

## Versions

- **Lite (free)** — the knowledge-range rule + NPC memo template.
  `lite/SKILL.md`
- **Full** — the complete skill: ledgers, pre-flight check, forgetting
  engine, talk profiles, session loop, and a worked example
  ("Mira of Saltwind Harbor"). `full/`
- **DX** — Full + a second campaign pack ("The Ashen Archive": three
  NPCs whose knowledge diverges across 10 in-story days) + a narrator
  persona pre-wired to StoryKeeper. `dx/`

Built and battle-tested in a live long-form campaign.
