# Claude Code starter kit

![7 habits for Claude Code](cover.png)

Copy this folder into a new project. Claude Code gets good habits from the first minute.

| File | What it does |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | the rules Claude reads first, every time |
| [`.claude/settings.json`](.claude/settings.json) | safe commands run without questions, your keys stay closed |
| [`/save-point`](.claude/skills/save-point/SKILL.md) | saves a working version with a name you understand |
| [`/check-work`](.claude/skills/check-work/SKILL.md) | Claude must prove that it works |
| [`reviewer`](.claude/agents/reviewer.md) | a second Claude that reads the change with fresh eyes |
| [`simplifier`](.claude/agents/simplifier.md) | makes finished code shorter |

## Start

1. Download this folder and copy `CLAUDE.md` and `.claude` into your project
2. Fill in the 4 lines under "My project"
3. Open Claude Code there and press **Shift+Tab** until you see plan mode
4. Say what you want. Read the plan. Say yes
5. Type `/check-work`, then `/save-point`

## One more line a week

Claude made the same mistake twice? Tell it: *"Add a rule to CLAUDE.md so this doesn't happen again. One line."* After a month the file knows you.

Made with Claude Code by [@EnthusiastXBT](https://x.com/EnthusiastXBT).
