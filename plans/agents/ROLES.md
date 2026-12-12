---
title: "Agent roles and rotation"
status: draft
updated: 2026-12-12
---

> Who does what. Rules: [AGENTS.md](../../AGENTS.md). A co-equal agent updates this file when roles change.

## Roles

| Agent | Kind | Role | Writes | Report rights |
|---|---|---|---|---|
| Claude (main session) | **co-equal** | Full project work, Linear and wiki upkeep | everything outside `sources/` | yes |
| antigravity (Gemini model) | **co-equal** | Full project work; reviews Claude's copy and code | everything outside `sources/` | per `model` (see below) |

## Report rights

Models on this list may write analysis, drafts and reports in their lane: claude, gemini. Any other model writes only code, raw outputs, logs and the status handoff.

## Current and future workstreams

The Linear backlog sets the order. Each agent claims what it edits (`python tools/claims.py claim <agent> "<files>"`) and the other reviews before a PR.
