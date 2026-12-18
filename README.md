# Occam's Makeup

A Claude skill for defaulting to the simplest approach that fully does the job. Less is more: of the options that work, Claude takes the plainest one and adds complexity only when it can name why the simpler version fails.

It covers code, scripts, analysis pipelines, method and figure design, choosing statistical tests, and explaining unexpected results. The core check is "what can I remove and still have it work?"

## The name

It's two rules about restraint put together.

**Occam's Razor**, after the 14th-century friar William of Ockham, says not to multiply assumptions beyond necessity: when two explanations fit the facts, prefer the one that needs fewer of them. That's the half of the skill about explaining results (check for an artifact or a units change before building a three-mechanism story) and choosing methods.

**The makeup rule** is the old styling advice, usually credited to Coco Chanel: before you leave the house, look in the mirror and take one thing off. Less is more. That's the half about what Claude produces, and it's where the skill's core check comes from: what can I remove and still have it work?

## Install

**Claude Code:** clone this repo into your skills folder.

```
git clone https://github.com/stdecker/occams-makeup ~/.claude/skills/occams-makeup
```

**Claude.ai:** upload `SKILL.md` where you manage your skills.

## Companion skills

SKILL.md refers to two other skills of mine, `lgtm` (keeps Claude inside the scope of a request) and `beep-boop-not` (writing style). They're optional. Without them, Occam's Makeup still works; Claude just won't have those references to follow.
