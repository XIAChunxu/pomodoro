# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A single-file Pomodoro timer web app. Open `pomodoro.html` in any browser — no build step, no dependencies.

## Repository

- Remote: `git@github.com:XIAChunxu/pomodoro.git`
- Branch: `master`

## Architecture

`pomodoro.html` contains everything inline: HTML structure, CSS styles (`<style>`), and JavaScript logic (`<script>`).

**Timer modes (seconds):**
- `work` — 25 min (1500s)
- `short` — 5 min (300s)
- `long` — 15 min (900s)

**Key JS functions:**
- `tick()` — decrements `remaining` each second, calls `finishSession()` at 0
- `finishSession()` — stops timer, plays chime, auto-switches mode (work→break→work; every 4th work→long break)
- `playChime()` — Web Audio API oscillator, ascending C-E-G when work ends, descending G-E-C when break ends
- `switchMode(mode)` — resets timer to a new mode
- `updateDisplay()` — syncs `#time` text and ring `strokeDashoffset` from `remaining`/`totalSeconds`

**UI state:** `running` (bool), `timerId` (setInterval handle), `mode` (string), `remaining`/`totalSeconds` (int).

**Ring indicator:** SVG circle with `stroke-dasharray` = `2π × 120` ≈ 753.98. Progress = `remaining / totalSeconds` mapped to `stroke-dashoffset`.
