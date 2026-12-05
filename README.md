# Method Skills

<p align="center"><img src="docs/images/banner.png" alt="Hand-drawn banner reading Method Skills, beside three numbered cards." width="800"></p>

<p align="center">
<a href="https://github.com/Smaraputra/method-skills/actions/workflows/validate.yml"><img src="https://img.shields.io/github/actions/workflow/status/Smaraputra/method-skills/validate.yml?branch=main&style=flat-square&label=CI&labelColor=111111" alt="CI"></a>
<a href="https://github.com/Smaraputra/method-skills/blob/main/LICENSE"><img src="https://img.shields.io/github/license/Smaraputra/method-skills?style=flat-square&labelColor=111111&color=555555" alt="License: MIT"></a>
<a href="https://github.com/Smaraputra/method-skills/commits/main"><img src="https://img.shields.io/github/last-commit/Smaraputra/method-skills?style=flat-square&labelColor=111111&color=555555" alt="Last commit"></a>
<a href="https://agentskills.io/specification"><img src="https://img.shields.io/badge/Agent_Skills-spec-555555?style=flat-square&labelColor=111111" alt="Agent Skills spec"></a>
<a href="https://github.com/Smaraputra/agent-skills#install"><img src="https://img.shields.io/badge/Claude_Code-plugin-555555?style=flat-square&labelColor=111111" alt="Claude Code plugin"></a>
<a href="https://developers.openai.com/codex/skills"><img src="https://img.shields.io/badge/Codex-skills-555555?style=flat-square&labelColor=111111" alt="Codex skills"></a>
</p>

Three small working-discipline skills: how an agent researches, reviews code, and changes code.

## Why

<p align="center"><img src="docs/images/how-it-works.png" alt="Flow diagram: primary sources, find the trigger, read then edit, say what ran." width="800"></p>

Agents fail in characteristic ways: citing docs they did not read, reporting review findings that rest on a wrong premise, and shipping diffs they never ran. Each skill in this set is a short checklist read before one kind of work, so the discipline is in context at the moment it applies rather than diluted across a global instruction file.

## What it does

<p align="center"><img src="docs/images/before-after.png" alt="Before-and-after panels: what goes wrong without the skill and what it does instead." width="800"></p>

### method-research

Primary sources first, every claim carrying its URL and its date or version. Separates what sources say from inference, marks unconfirmed items as unverified, and splits broad questions into bounded sub-questions for parallel subagents.

### method-code-review

A finding needs a trigger: the concrete input or sequence that produces the wrong result, traced through the code that was read. Reports most-severe-first with `file:line`, labels each finding CONFIRMED or PLAUSIBLE, and says plainly when an area is clean.

### method-implementation

Read the code and its callers before editing, find the project's own checks before changing anything, behavior test first, keep the diff inside the task, and report each verification as the command and its output, with "not run" said out loud when it was not run.

## When it kicks in

- "Check whether this library still supports that API before we rely on it."
- "Review this diff before I merge it."
- "Add the feature, following how this codebase does things."
- "A review tool flagged these findings, tell me which are real."

## Install

With the skills CLI, pick one skill from the repo (sends anonymous telemetry unless `DISABLE_TELEMETRY=1` is set):

```bash
npx skills add Smaraputra/method-skills --skill method-research
npx skills add Smaraputra/method-skills --skill method-code-review
npx skills add Smaraputra/method-skills --skill method-implementation
npx skills add Smaraputra/method-skills -g    # all projects
```

With Claude Code, as a plugin:

```text
/plugin marketplace add Smaraputra/agent-skills
/plugin install method-skills@smaraputra-skills
```

Manually, copy the skill folder you want from `skills/` into `~/.claude/skills/`, `~/.agents/skills/`, or a project's `.agents/skills/` directory.

## Requirements

None beyond an agent that reads Agent Skills.

## What's inside

```text
skills/
  method-research/SKILL.md         source discipline and verification rules
  method-code-review/SKILL.md      finding, reporting and acting-on-findings rules
  method-implementation/SKILL.md   before/during/after-edit discipline
```

## Works well with

- [adopt-or-build](https://github.com/Smaraputra/adopt-or-build): method-implementation defers new dependencies to it.
- The optional [superpowers](https://github.com/obra/superpowers) set overlaps this space with deeper process skills.

## License

MIT
