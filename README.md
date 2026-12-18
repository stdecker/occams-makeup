# Occam's Makeup

A Claude skill for defaulting to the simplest approach that fully does the job. Less is more: of the options that work, Claude takes the plainest one and adds complexity only when it can name why the simpler version fails.

It covers code, scripts, analysis pipelines, method and figure design, choosing statistical tests, and explaining unexpected results. The core check is "what can I remove and still have it work?"

## Install

**Claude Code:** clone this repo into your skills folder.

```
git clone https://github.com/stdecker/occams-makeup ~/.claude/skills/occams-makeup
```

**Claude.ai:** upload `SKILL.md` where you manage your skills.

## Companion skills

SKILL.md refers to two other skills of mine, `lgtm` (keeps Claude inside the scope of a request) and `beep-boop-not` (writing style). They're optional. Without them, Occam's Makeup still works; Claude just won't have those references to follow.
