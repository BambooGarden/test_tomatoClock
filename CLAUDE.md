# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A Pomodoro (番茄时钟) timer — a single-page web app in Chinese (zh-CN). The entire application lives in one `index.html` file with inline `<style>` and `<script>` sections (no build tools, no dependencies, no package manager).

## Development

Open `index.html` directly in a browser. No server or build step required.

## Architecture

Single-file structure (`index.html`):
- **CSS** — dark theme, responsive (480px breakpoint), color-coded modes (red=work, green=short break, blue=long break), animations for the cat mascot and timer pulse
- **JS** — vanilla ES6, no frameworks. Key state: `mode`, `timeLeft`, `running`, `completedToday`, `pomodorosInCycle`
- **Timer logic** — 25min work → 5min short break, auto-switches to 15min long break after 4 pomodoros
- **Ring progress** — SVG circle with `stroke-dashoffset` driven by elapsed fraction
- **Particle system** — canvas-based background particles, color-matched to current mode
- **Notifications** — Web Notifications API + Web Audio API beep on completion
