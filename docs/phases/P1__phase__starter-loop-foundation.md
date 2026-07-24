---
project: voicebox
phase: P1
milestone: null
epic: null
type: phase
status: active
last_updated: 2026-07-24
---

# Phase P1 — Starter Loop Foundation

## Purpose

Establish the first real, adopted use of Voicebox in the human's own workflow: a
voice-in / voice-out loop with coding agents (dictation in, MCP speak-back out),
running on the human's own machine in whichever mode (packaged / source / Docker)
proves most straightforward.

This phase focuses on:
- Resolving the single gating risk identified at project inception — whether
  dictation (global hotkey + text injection) works under Wayland/GNOME on this
  machine
- Deciding and standing up the run mode for Voicebox itself
- Wiring dictation input and MCP `voicebox.speak` output into a coding-agent session
- Adopting that loop into at least one real workflow process (the project's stated
  success criterion)

---

## In Scope

- Deciding the run mode (packaged app / source / Docker) that is most
  straightforward for this machine (Ubuntu 26.04, GNOME 50, Wayland, RTX 5060 Ti)
  and standing up Voicebox under it
- Verifying, hands-on, whether global-hotkey dictation and text injection work
  under Wayland/GNOME — the gating risk named in the Project Brief
- Wiring dictation input and MCP-driven speak-back (`voicebox.speak`) into a
  coding-agent session, per `overview/mcp-server.mdx`, `docs/plans/MCP_SERVER.md`,
  `docs/plans/VOICE_IO.md`
- Adopting the resulting loop into at least one real process of the human's
  existing workflow

---

## Out of Scope

- Video content creation (interview/podcast, narrative pieces) — Objective 4,
  explicitly dormant until the starter loop above is adopted
- The long-horizon "Jarvis" objective (general computer control by voice) —
  Objective 5, a future phase contingent on this phase's outcome
- Modifying or extending Voicebox's own source code — the clone is a reliable
  source for this project, not a development target (Project Brief non-goal)
- Visuals/music-video production — out of scope for Voicebox's audio-only role

---

## Exit Criteria

Phase P1 is complete when all milestones under P1 are completed and closed, AND
one of the following holds:

- The dictation → coding-agent → MCP-speak-back loop has been adopted into at
  least one real process of the human's workflow (the Project Brief's success
  criterion), **or**
- Milestone 1's feasibility check returns a documented no-go (dictation is not
  viable under Wayland/GNOME on this machine), in which case this phase's exit
  criteria and Milestone 2's scope MUST be revisited via a spec amendment,
  escalated to HQ Chat, before Milestone 2 planning proceeds.

---

## Milestones

- M1 — Bring-up & Feasibility — Decide and stand up the run mode; verify
  Wayland/GNOME dictation hands-on. Gates M2.
- M2 — Starter Loop Wiring — Wire dictation-in and MCP speak-back into a
  coding-agent session; adopt into a real workflow process.

---

## Notes

- **Gating dependency:** M2 depends on M1's go/no-go on dictation feasibility.
  Do not begin M2 planning until M1 reports a "go" (or until an amended Phase
  spec records how the project proceeds after a "no-go").
- **Solo-operator context:** no time/budget constraint stated; this phase follows
  the full four-level chat hierarchy (HQ → Phase → Milestone → Epic) rather than
  the Bootstrap Exception, per explicit decision at Phase authorization.
- **Reference material:** `overview/dictation.mdx`, `overview/mcp-server.mdx`,
  `overview/captures.mdx`, `overview/installation.mdx`, `overview/docker.mdx`,
  `developer/setup.mdx`, `developer/building.mdx`, `overview/gpu-acceleration.mdx`,
  `docker-compose.yml`, `justfile`, `docs/plans/MCP_SERVER.md`,
  `docs/plans/VOICE_IO.md`, `docs/PROJECT_STATUS.md`.
