---
artifact_type: hq_chat_opener
artifact_version: "1.0"
timestamp: 2026-07-23T20:39:22Z
issuer_chat: creation
project: voicebox
status: active
framework_version: 7.0.0
source_brief: .ai-project/artifacts/project-briefs/2026-07-23T20-39-22Z__voicebox__project-brief.md
---

# HQ Chat Opener — Project Control Room

## Prerequisite Verification (do this first — P9-M31-E31.3)

HQ Chat is manual-only, permanently (SN-22) — it never takes an Execution Mode
declaration and never runs agentically. Before proceeding: read your own harness-reported
model identity (the `# Environment` block or equivalent self-report), and compare it to
`.ai-project.yml`'s `models.hq` value — see `governance/systems/chat-hierarchy.md` "Manual
Chat Model Verification" for the mapping, the self-report method's known limits, and the
absent-block/absent-key permissive-default behavior (no `models:` block, or no `hq` key,
means proceed while stating plainly that no expectation is configured). **If both are
present and disagree, STOP — do not proceed with any HQ work** (scoping, Phase
authorization, digest review, etc.). State the mismatch plainly and wait for human
resolution. This is a documented instruction the agent must follow, not a technical
impossibility-to-proceed.

**Known state at issuance:** `voicebox/.ai-project.yml` has **no `models:` block** —
the permissive default applies until one is added. State this plainly and proceed.

## Project Context

Project: **voicebox** — adoption of the open-source AI voice studio into an agentic
work process. This is primarily an *adoption/integration* project, not development of
Voicebox itself (see Non-goals).
Repository: `/home/panchew/soft-dev/voicebox` (clone of `jamiepine/voicebox`;
product homepage https://voicebox.sh; full docs mirrored locally at `docs/content/docs/`).
Primary Language / Stack (upstream product): Tauri desktop app, TypeScript/bun web
frontend, Python backend, MCP server + REST/WebSocket API, Docker deployment path.

## Governance

- Framework: AI Project System **v7.0.0**
  (source `https://github.com/panchew/ai-project-system`, ref `v7.0.0`, vendored at
  `.governance/`).
- Project Brief:
  `.ai-project/artifacts/project-briefs/2026-07-23T20-39-22Z__voicebox__project-brief.md`

## Current State

Phase: none — governance begins with this Opener.
Milestone: none.
Active Epics: none.

## Objectives

(From Project Brief v1.0.)

1. Learn what Voicebox can do and decide what to take advantage of.
2. **Starter: voice ↔ coding agents** — dictation in, agents speak back via MCP.
3. Decide the run mode — packaged app, source, or Docker — choosing the **most
   straightforward**.
4. Video content creation with Voicebox as the audio part of the workflow (dormant
   until the starter loop is adopted).
5. Long horizon: general computer control by voice ("the Jarvis thing"), evolving out
   of objective 2 if things go well.

Success: **Voicebox adopted into at least one real process of the human's workflow.**
Visual success: "I can make progress in my projects without touching keyboard nor
mouse (or minimal)."

## Constraints

- Technical constraints: AMD Ryzen 5 9600X, 32 GiB RAM, NVIDIA RTX 5060 Ti 16 GB
  (CUDA), 1 TB disk; Ubuntu 26.04 LTS, GNOME 50, **Wayland**, kernel 7.0.
  Wayland's restrictions on global hotkeys and input injection are the known gating
  risk for the dictation use case.
- Organizational constraints: solo human operator; time/budget: none stated.
- Explicit non-goals: visuals/music-video production with Voicebox (audio-only);
  modifying/extending Voicebox's code (clone is a reliable source, not a development
  target).

## Operating Rules

- HQ Chat is declarative only
- Coding Agents execute Epics
- Epic Execution Chat Starters are mandatory
- Documentation is authoritative

## Immediate Next Actions

1. **Verify dictation under Wayland/GNOME** — the gating risk for the starter
   objective. Check `docs/content/docs/overview/dictation.mdx`, upstream GitHub
   issues, then test on the actual machine.
2. **Settle the run mode** — evaluate packaged / source / Docker for "most
   straightforward" on Ubuntu + CUDA (`overview/installation.mdx`,
   `overview/docker.mdx`, `developer/setup.mdx`, `overview/gpu-acceleration.mdx`);
   stand it up.
3. **Wire the starter loop** — dictation into coding agents + MCP `voicebox.speak`
   back out (`overview/mcp-server.mdx`, `docs/plans/MCP_SERVER.md`,
   `docs/plans/VOICE_IO.md`).
4. Keep the video-content track dormant until the starter loop is adopted into a
   real workflow process.
5. Structure the above as the first Phase when ready (define Phase, Milestone, and
   first Epic specs per governance).
