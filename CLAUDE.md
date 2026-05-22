# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- Dev server: `npm run dev` (http://localhost:5173)
- Build: `npm run build`
- Lint: `npm run lint` (ESLint 9 flat config — no Prettier in this project)

## Code Style

- JavaScript only — do not suggest TypeScript migration despite `@types` packages being present
- ESLint flat config (`eslint.config.js`) — run `npm run lint` after edits to verify

## Working on This Codebase

- Fix bugs one at a time; confirm with the user before moving to the next issue
- No test suite is configured — use `npm run lint` and manual browser checks to verify changes
- Known bug: transaction amounts are stored as strings, causing string concatenation instead of numeric addition in the summary card calculations (`src/App.jsx`)
