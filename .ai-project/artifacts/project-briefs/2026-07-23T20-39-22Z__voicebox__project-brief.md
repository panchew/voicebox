---
artifact_type: project_brief
artifact_version: "1.0"
timestamp: 2026-07-23T20:39:22Z
issuer_chat: creation
project: voicebox
status: accepted
framework_version: 7.0.0
---

# Project Brief — Voicebox Adoption

## Vision

I am harnessing everything IT-related to agentic tools. For my software development
work I run my own governance system on top of any coding agent (Claude Code, OpenCode,
Cline, Copilot); I'm mid-way through wiring everything up so my time goes to projects
and errands, not configuration. Voicebox — the open-source, local-first voice studio —
is a candidate component: the spark is instructing "someone" to manipulate the computer
as if I were doing it with my hands.

## Goals

1. Learn what Voicebox can do and decide what to take advantage of.
2. **Starter: voice ↔ coding agents** — dictation in, agents speak back via MCP.
3. Decide the run mode — packaged app, source, or Docker — choosing **the most
   straightforward**.
4. Video content creation with Voicebox as the audio part of the workflow
   (interview/podcast format, narrative "speaking my mind" pieces).
5. **Long horizon: the Jarvis thing** — general computer control by voice, evolving
   out of goal 2 if things go well.

## Non-goals

- Visuals/music-video production *with Voicebox* — it is audio-only; visuals come
  from other tools.
- Modifying/extending Voicebox's code — the clone exists as a reliable source, not
  (currently) a development target.

## Success criteria

Voicebox adopted into at least one real process of my workflow.

## Visual success

"I can make progress in my projects without touching keyboard nor mouse (or minimal)."

*(Described state; no reference image or hosted visual bound.)*

## Constraints

- **Hardware:** AMD Ryzen 5 9600X (12 threads), 32 GiB RAM, NVIDIA RTX 5060 Ti
  **16 GB VRAM**, 1 TB disk.
- **OS:** Ubuntu 26.04 LTS, GNOME 50, **Wayland**, kernel 7.0.
- **Time/budget:** none stated.

## Open questions

1. Does dictation (global hotkey + text injection) work under Wayland/GNOME?
   — "Let's find out." **Gating risk for the starter goal; verify early.**
2. Which run mode is most straightforward on this machine (packaged / source / Docker)?
3. Video-content topics: in the human's head, deferred until that track activates.

## Reference material (mapped during inception)

- Full docs mirrored locally in the clone: `docs/content/docs/` (matches
  https://docs.voicebox.sh).
- Starter thread (voice ↔ agents): `overview/dictation.mdx`, `overview/mcp-server.mdx`,
  `overview/captures.mdx`, `docs/plans/MCP_SERVER.md`, `docs/plans/VOICE_IO.md`.
- Run-mode decision: `overview/installation.mdx`, `overview/docker.mdx`,
  `developer/setup.mdx`, `developer/building.mdx`, `overview/gpu-acceleration.mdx`,
  `docker-compose.yml`, `justfile`.
- Video track (dormant): `overview/voice-cloning.mdx`, `overview/stories-editor.mdx`,
  `overview/voice-personalities.mdx`, `overview/generating-speech.mdx`.
- Maturity check: `docs/PROJECT_STATUS.md`.
