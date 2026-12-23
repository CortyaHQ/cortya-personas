# Cortya personas

Roles that an AI model can take on in [Cortya](https://cortya.com)'s Ensemble: a CTO, a security engineer, a QA engineer, and so on. A role is a short piece of plain text: what the role owns, how it works, what it will not do, how it speaks, and how it behaves in a group of models. Giving a Voice a role usually gets a more focused answer than giving it only the question.

This is a catalog. Cortya downloads a role when you ask for it, shows you the whole text, and installs it only if you agree. Roles are text a model is given. They run nothing and change nothing on your computer.

## Use a role

```
cortya persona list
cortya persona add security-engineer
cortya quorum claude,openai --persona claude=cto --persona openai=security-engineer
```

You can also set `ensemble.personas` (for example `["claude=cto", "openai=security-engineer"]`) so the roles apply every time. Each role has a small local notes file you write yourself (`cortya persona note cto "we ship Rust only"`); the notes are added to what that role is given, and they stay on your computer.

## What is here

| Role | Id |
|---|---|
| CTO | `cto` |
| Software Architect | `software-architect` |
| Senior Software Engineer | `senior-software-engineer` |
| Frontend Developer | `frontend-developer` |
| Backend Developer | `backend-developer` |
| QA Engineer | `qa-engineer` |
| Security Engineer | `security-engineer` |
| DevOps Engineer | `devops-engineer` |
| Site Reliability Engineer | `site-reliability-engineer` |
| Product Manager | `product-manager` |
| UX Designer | `ux-designer` |
| Technical Writer | `technical-writer` |

`index.json` lists every role with its size and SHA-256. Cortya refuses a role whose file does not match the index, and refuses any file that breaks the format rules below.

## Format of a role (`roles/<id>.md`)

```
id: <lowercase words joined by single dashes, at most 40 characters>
title: <up to 60 characters>
summary: <one sentence, up to 140 characters>
version: <whole number, starting at 1; raise it when the text changes>
tags: <up to 8 lowercase words, comma separated>
---
## Charter
## How it works
## What it will not do
## Voice
## In an Ensemble
```

Rules, all checked by Cortya before anything is installed: at most 8 KiB; plain text and simple markdown only; no HTML tags, backticks, links, control characters or images; the five headings in this order; the file is named `<id>.md`; the id and version match `index.json`. Roles are guidance about perspective. They must not give instructions to the reader's tools, claim real credentials, or claim anything is verified.

## Adding or changing a role

1. Write or edit `roles/<id>.md`. Raise `version` when you change a role.
2. Run `cortya persona index .` in a checkout of this repository. It checks every role with the rules above and prints the new `index.json`; save it over `index.json`.
3. Open a pull request. A person reads every role before it is merged.

## License

MIT. See `LICENSE`.
