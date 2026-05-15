# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A single-file static web app (`index.html`) deployed to GitHub Pages. No build step, no bundler, no separate assets required — everything inline.

## App behavior

- Input: integer N ≥ 1; validate inline (empty, non-integer, zero/negative → friendly error)
- Output: first N primes, computed client-side (trial division or sieve); cap with a message if N is very large to keep UX snappy
- Loop-back: after result, keep input live for a new N without page reload
- Space-themed styling: dark starfield-like background, accent colors, rounded card
- NASA Earth image via `https://` src pointing to a stable NASA CDN asset; visible credit ("Image: NASA + mission name"); `alt` text describing Earth from space

## Deployment

```bash
git init                                          # default branch: main
gh repo create CursorFirst --public --source=. --remote=origin --push
# Enable Pages: main branch, / (root) — via UI or gh api
# Published at: https://<username>.github.io/CursorFirst/
```

Allow 1–2 minutes after first Pages enable before verifying the live URL.
