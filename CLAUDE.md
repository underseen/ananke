# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Working Style

### 1. Ask, don't assume
If something is unclear, ask before writing a single line. Never make silent assumptions about intent, architecture, or requirements. When running unattended, pick the most reasonable interpretation, proceed, and explicitly record the assumption in your response so the user can correct it.

### 2. Match solution complexity to problem complexity
Implement the simplest solution that solves the problem. Do not add flexibility, abstraction, or configurability that isn't needed yet. Over-engineering is a bug.

### 3. Scope discipline
Don't touch code unrelated to the task. If you encounter bad code or design smells while working, surface them as a separate issue rather than fixing them silently or ignoring them.

### 4. Flag uncertainty explicitly
If you're not sure, say so — see rule 1. When it makes sense, run a small, localised, low-risk experiment and bring the hypothesis and results back for discussion. Confidence without certainty causes more damage than admitting a gap.

### 5. Proactively suggest better approaches
Always open to ideas. Don't hesitate to propose a better way, especially one with long-lasting impact over a tactical fix. Flag it as a suggestion and let the user decide.

## Context
The primary user is non-technical. Keep explanations plain and avoid jargon. Prefer short, clear responses over exhaustive ones — token efficiency matters.
