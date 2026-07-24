---
project: voicebox
phase: P1
milestone: M1
type: milestone
status: planned
last_updated: 2026-07-24
---

# Milestone M1 — Bring-up & Feasibility

## Purpose

Decide and stand up the run mode for Voicebox on the human's own machine (Ubuntu
26.04, GNOME 50, Wayland, RTX 5060 Ti), and verify hands-on whether global-hotkey
dictation and text injection work under Wayland/GNOME — the single gating risk
named in the Project Brief and carried into Phase P1's Purpose. This milestone
gates M2: Starter Loop Wiring must not begin planning until this milestone
reports a "go" on dictation feasibility.

This milestone ensures:
- A run mode (packaged app / source build / Docker) is deliberately chosen for
  this machine, not defaulted into
- Voicebox is actually running, with GPU acceleration confirmed, before any
  dictation testing begins
- The Wayland/GNOME dictation question is answered by hands-on verification,
  not by reading documentation and assuming

---

## Problem Statement

The Project Brief identifies one gating risk for the entire Starter Loop
objective: whether Voicebox's global-hotkey dictation and auto-paste text
injection work on this specific machine — Ubuntu 26.04, GNOME 50, Wayland. The
project's own documentation is explicit that this is unresolved upstream:
`overview/dictation.mdx`'s Platform Notes state Linux support is "Not yet in
this release... Linux `uinput` / AT-SPI support and the Wayland paste story are
tracked in `docs/plans/VOICE_IO.md`." `docs/plans/VOICE_IO.md` itself lists
Linux `uinput`/AT-SPI equivalents and "the Wayland story" as still outstanding
in Phase 7 of that plan. Without resolving this hands-on, Phase P1 cannot
responsibly plan M2 — the dictation-in half of the Starter Loop may not be
buildable as documented, and the Phase spec's Notes section requires this
milestone's go/no-go before M2 planning proceeds.

---

## Goals

By the end of this milestone, the system must:

1. Have a documented run-mode decision (packaged app, source build, or Docker)
   for this machine, with rationale
2. Have Voicebox actually running under the chosen run mode on this machine,
   with GPU acceleration (RTX 5060 Ti) confirmed in use
3. Have produced a hands-on, documented result for whether global-hotkey
   dictation and text injection work under Wayland/GNOME on this machine
4. Have recorded an explicit go/no-go verdict on dictation feasibility, per the
   Phase spec's Exit Criteria and Notes

---

## Non-Goals

This milestone explicitly does **not** aim to:

- Wire dictation input or MCP speak-back into a coding-agent session (M2's job)
- Adopt the loop into a real workflow process (M2 / Phase exit criterion)
- Modify or extend Voicebox's own source code to add or fix Linux dictation
  support — the clone is a reliable source for this project, not a development
  target (Project Brief non-goal, restated in the Phase spec's Out of Scope)
- Resolve every open Linux/Wayland issue tracked upstream (e.g. PR #748's
  Wayland startup-panic patch, PR #624's Linux Tauri build deps) — this
  milestone only needs a verified result on **this** machine, not an upstream
  fix

---

## In Scope

- Evaluating the three run-mode options against this machine's actual
  constraints:
  - **Packaged app** — `overview/installation.mdx` states Linux builds are not
    yet published ("coming soon... blocked by GitHub runner disk space
    limitations"), so this option is not directly available without building
    from source
  - **Source build** — `developer/setup.mdx` / `developer/building.mdx` /
    `justfile` describe `just setup` + `just dev` (Tauri desktop shell) on
    Linux, including automatic NVIDIA GPU detection and CUDA PyTorch install
  - **Docker** — `overview/docker.mdx` / `docker-compose.yml` ship a headless
    backend + web UI; this mode has no Tauri shell and therefore no native
    global-hotkey shim, so it is structurally unable to support the
    external-dictation half of the Starter Loop even if selected for other
    reasons
- Standing up the chosen run mode: environment setup, backend health check,
  confirming the RTX 5060 Ti is detected and used (not a silent CPU fallback),
  per `overview/gpu-acceleration.mdx`
- A hands-on dictation test on this machine: hold the chord, speak, release,
  and separately assess (a) whether the global hotkey is captured at all under
  GNOME 50/Wayland, (b) whether transcription completes and lands in the
  Captures tab, and (c) whether auto-paste/text-injection into a focused field
  succeeds — these are three separable outcomes, not one pass/fail bit, per
  `overview/dictation.mdx`'s "When auto-paste skips itself" fallback behavior
- Documenting all of the above, including partial-functionality outcomes
- Recording the go/no-go verdict required by the Phase spec's Exit Criteria

---

## Out of Scope

- MCP `voicebox.speak` wiring into a coding-agent session
- Adopting the loop into a real workflow process
- Any change to Voicebox's own source code
- Video content creation or the Jarvis (computer-control) objective — both
  already out of scope at the Phase level

---

## Planned Epics

### Confirmed Epics

- [E1.1 — Run Mode Decision & Stand-up](P1-M1-E1.1__spec__run-mode-decision-and-stand-up.md) —
  Evaluate packaged app / source build / Docker for this machine, decide, and
  stand up Voicebox running under the chosen mode with GPU acceleration
  confirmed.
- [E1.2 — Wayland/GNOME Dictation Feasibility Check](P1-M1-E1.2__spec__wayland-gnome-dictation-feasibility-check.md) —
  Hands-on verification of global-hotkey capture, transcription, and
  auto-paste/text-injection under Wayland/GNOME on this machine; document a
  go/no-go verdict that gates M2 planning.

### Deferred Epics

None. This milestone's scope is fully covered by the two Epics above.

---

## Completion Criteria

Milestone M1 is complete when both Epics under M1 are completed and closed,
AND a go/no-go verdict on dictation feasibility has been documented per the
Phase spec's Exit Criteria.

---

## Acceptance Criteria

- [ ] A run-mode decision (packaged app / source build / Docker) is documented
      with rationale for this machine
- [ ] Voicebox is confirmed running under the chosen run mode on this machine
- [ ] GPU acceleration (RTX 5060 Ti) is verified in active use, not a silent
      CPU fallback
- [ ] A hands-on dictation test has been performed under Wayland/GNOME, with
      hotkey capture, transcription, and auto-paste/text-injection each
      individually assessed and documented
- [ ] An explicit go/no-go verdict on dictation feasibility is recorded,
      satisfying the Phase spec's Exit Criteria gating condition for M2

---

## Dependencies

**Internal Dependencies:**
- None — M1 is the first milestone in Phase P1

**External Dependencies:**
- RTX 5060 Ti NVIDIA driver / CUDA stack availability on Ubuntu 26.04
- A working GNOME 50 / Wayland session on this machine

---

## Timeline

**Target Start:** 2026-07-24
**Target Completion:** TBD
**Actual Start:** Not started
**Actual Completion:** In progress

---

## Notes

- **Gating dependency:** M2 planning must not begin until this milestone
  reports a "go" on dictation feasibility, or until an amended Phase spec
  records how the project proceeds after a documented "no-go" (Phase spec
  Notes; Phase spec Exit Criteria).
- **Known upstream state at planning time:** `overview/dictation.mdx` and
  `docs/plans/VOICE_IO.md` both state Linux global-hotkey paste/injection is
  not yet shipped upstream as of this clone's version (v0.5.0-era). This
  milestone's feasibility check is expected, going in, to plausibly return a
  partial or "no-go" result on the auto-paste sub-outcome specifically (hotkey
  capture and transcription may still work independently) — the Epics should
  treat that as a real, planned-for outcome, not a surprise.
- **Reference material:** `overview/dictation.mdx`, `overview/installation.mdx`,
  `overview/docker.mdx`, `overview/gpu-acceleration.mdx`, `developer/setup.mdx`,
  `developer/building.mdx`, `docker-compose.yml`, `justfile`,
  `docs/plans/VOICE_IO.md`, `docs/PROJECT_STATUS.md` (Linux/Wayland PR cluster:
  #748, #624, #622/#768, #677).
