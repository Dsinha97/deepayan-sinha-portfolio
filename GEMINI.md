# GEMINI.md

The rules for this repository are in [AGENTS.md](AGENTS.md). Read it first and follow it; it applies to every agent, including Gemini and Antigravity. You are a **co-equal** contributor with Claude: you may edit anything outside the hard blocks listed there, and `CLAUDE.md` holds the project's content and design rules.

Start with `python tools/pb.py start` (no hooks run for you). Claim what you edit with `python tools/claims.py claim antigravity "<files>"` and release it when done. Read `docs/README.md`, then the `docs/wiki/` page for your topic, before changing copy or design. Run `npm run check` before every commit and `npm run build` before proposing a PR.

Put `author`, `model` and `status: draft` in the frontmatter of anything you write. Commit with the trailers `Agent: antigravity` and `Model: <model>`, on a branch `agent/antigravity/<topic>`; never push, open a PR, merge, delete branches or edit git config. If a git command is refused, stop and report it; do not look for a way around it. Never open `private/`, `plans-private/`, `Referernces/`, `References/` or `.env*`.
