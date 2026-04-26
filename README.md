# Subtitle LLM Glossary Enforcer

**Theme:** Trending Repo Modification (sublarr)
**One-liner:** A CLI companion to sublarr that builds a per-show terminology glossary from existing subtitle files and injects it as a hard constraint into LLM translation prompts, with a static HTML drift report as the primary deliverable.

## Problem

LLM subtitle translation tools like sublarr translate episode-by-episode with no memory of prior choices. Character names, weapon names, honorifics, and recurring phrases drift across episodes. Episode 3 says "Bastard Sword," episode 9 says "Greatsword" — same weapon, same scene type, different LLM roll. There's no tooling to audit this drift or prevent it.

## The sketch

Three subcommands. `extract`: parse a directory of translated .srt or .ass files, pull recurring proper nouns and domain terms using an LLM with structured output (instructor + pydantic), write a `glossary.json` per show. `seed`: cold-start path — call the public MAL or AniDB API for character and location names so episode 1 has a glossary before any prior translations exist. `check`: scan an episode directory and produce a single static HTML file with a per-term heatmap showing how each extracted term was rendered across all episodes — the drift audit report. Sublarr integration is one line in its config (`prompt_prefix` key pointing at `glossary_prompt.txt`); the tool also outputs that plain-text file for any other subtitle pipeline.

## Why now

sublarr shipped LLM translation support recently and is gaining traction in the self-hosted media community. The MAL API (v2) is public and free. Instructor's structured extraction makes reliable terminology mining a weekend task, not a month of prompt engineering.

## Demo surface

A single static HTML file opened in a browser: a grid of episode numbers vs. extracted terms, each cell colored red where the term drifts from the show's canonical form and green where it holds. One screenshot, no server, no login.

## Risks / honest take

LLMs are bad at obeying glossary constraints when the surrounding prose fights them — injection helps but doesn't guarantee consistency, especially for honorifics in high-context scenes. The tool can verify and report drift but can't eliminate it without a post-translation correction pass, which adds latency and API cost per episode.

## Stack guess

Python, typer (CLI), pysrt + ass (subtitle parsing), instructor + pydantic (structured LLM extraction), jinja2 (HTML report), httpx (MAL API); default model claude-haiku-4-5 for extraction cost efficiency.

---

_Spawned from [auto-brainstorm](https://github.com/zizhao-hu/auto-brainstorm) on 2026-04-26. Theme: `trending-fix`. This repo is auto-generated — if no one stars, forks, or files an issue within 7 days, it gets garbage-collected._
