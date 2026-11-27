> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/codebase-valuation)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/codebase-valuation/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 💰 codebase-valuation

**What a repo would cost to build from scratch (COCOMO), next to what git shows really happened. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/codebase-valuation)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/codebase-valuation?style=social)](https://github.com/milad-ahmd/codebase-valuation)
![Category](https://img.shields.io/badge/category-Fun%20%26%20Viral-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/codebase-valuation/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- codebase-valuation
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/codebase-valuation /tmp/codebase-valuation
mkdir -p ~/.claude/skills && cp -r /tmp/codebase-valuation/skills/codebase-valuation ~/.claude/skills/
```

**Per project:** copy `skills/codebase-valuation` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/codebase-valuation/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
How much would this repo cost to build from scratch?
Make a cost-to-build card for my README
```

The full workflow, rules and output format are in [`SKILL.md`](skills/codebase-valuation/SKILL.md).

## 🔎 Sample output

`valuation.py` is plain Python 3 with no dependencies and only reads files and git. Real output on the agent-skills repo itself:

```text
$ python3 valuation.py

Codebase valuation: agent-skills (git ls-files, 245 files counted)

Language     Files       Code   Comment     Blank
Python         101     29,509       387     4,279
HTML            91      5,945         0       197
Shell            4        180        28        19
TypeScript      23        128         3        13
CSS              3        113         0        11
XML              1         78         0         0
Go               7         40         4        15
JavaScript       6         33         1         4
Ruby             2         19         0         1
Java             1         11         0         3
Svelte           3          9         0         1
C#               1          6         0         1
Kotlin           1          6         0         2
SQL              1          3         0         0
Total          245     36,080       423     4,546
Skipped: 16 binary, 264 docs or data, 1 lockfile, 2 minified or generated, 15 not a recognised language, 1 vendored or build output

Basic COCOMO, organic mode, on 36.1 KLOC of code:
  Effort    103.6 person-months
  Schedule  14.6 months
  People    7.1
  Cost      $1,166,196  (salary $56,286 a year x overhead 2.4)

Estimated: 7.1 people for 14.6 months
Actually: 2 authors, 69 commits over 1.1 months, 2026-10-25 to 2026-11-27

Caveat: COCOMO is a 1981 model estimate, not a valuation; lines of code are a poor proxy for value.
```

Every constant and default is sourced in `references/sources.md` (Boehm's basic COCOMO through SLOCCount and scc). Pass `--salary` for today's wages; `--svg card.svg` draws the estimate next to what git shows really happened, with the caveat on the card.

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
