# AGENTS.md — Saturnych (GitHub profile)

Instructions for coding agents working in this repository. Humans: see [README.md](./README.md). Public LLM/ATS notes: [public/llms.txt](./public/llms.txt).

## Project overview

Special GitHub **profile README** repo for **Denis Glebko** ([@Saturnych](https://github.com/Saturnych)). The file `README.md` at the repo root is what GitHub renders on https://github.com/Saturnych.

| Item              | Value                                                      |
| ----------------- | ---------------------------------------------------------- |
| Profile           | https://github.com/Saturnych                               |
| Canonical CV site | https://saturnych.cv (also https://denisglebko.cv)         |
| CV source repo    | https://github.com/Saturnych/denisglebko.cv                |
| Default branch    | `master`                                                   |
| Stack here        | Markdown only (no build / no deploy pipeline in this repo) |

This repo is **not** the CV product. Do not invent employers, dates, titles, or skills. Prefer facts from the live CV (`saturnych.cv`) and the `denisglebko.cv` repo’s `src/content/cv.ts` when syncing bio text.

## Repository map

```
README.md                        # Profile bio shown on github.com/Saturnych
index.html                       # Legacy / unused Pages leftover — do not treat as source of truth
public/llms.txt                  # Guidance for external LLMs / ATS reading this repo
AGENTS.md                        # This file — shared agent instructions
CLAUDE.md                        # Claude Code entry (@AGENTS.md)
.github/copilot-instructions.md  # GitHub Copilot
.cursor/rules/project.mdc        # Cursor always-on rule
```

## Content rules

1. **Profile surface:** only `README.md` is rendered by GitHub as the profile. Keep it concise and scannable unless the user asks for a redesign.
2. **Facts:** keep title, location, stack, and links aligned with [saturnych.cv](https://saturnych.cv). Spelling: **Fullstack** (one word).
3. **Contacts:** email `m@saturnych.cv`, LinkedIn `https://www.linkedin.com/in/saturn/`, CV `https://saturnych.cv`.
4. **Do not** expand this repo into a second CV site. Point people to `saturnych.cv` for the full resume.
5. **`index.html`:** leave alone unless the user explicitly asks to change or remove Pages leftovers.
6. **`public/llms.txt`:** keep H1 + short summary + Markdown links `[text](url)` so agents/ATS can parse it.

## Git / PR habits for agents

- Prefer feature branches `cursor/<short-name>-62c5` off `master`.
- Keep commits focused; no secrets.
- When updating bio from the CV site, sync with the English CV narrative (this README is English-only).

## Related agent files

| File                                                                 | Role                                          |
| -------------------------------------------------------------------- | --------------------------------------------- |
| [AGENTS.md](./AGENTS.md)                                             | Shared instructions (this file)               |
| [CLAUDE.md](./CLAUDE.md)                                             | Claude Code entry — imports AGENTS.md         |
| [.github/copilot-instructions.md](./.github/copilot-instructions.md) | GitHub Copilot / coding agent                 |
| [.cursor/rules/project.mdc](./.cursor/rules/project.mdc)             | Cursor always-on project rule                 |
| [public/llms.txt](./public/llms.txt)                                 | Instructions for _external_ LLM / ATS readers |

Full CV agent docs live in [denisglebko.cv](https://github.com/Saturnych/denisglebko.cv) (`AGENTS.md` there).
