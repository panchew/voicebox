---

# Epic Execution Chat Starter — E1.1

**Epic:** E1.1 — Run Mode Decision & Stand-up
**Phase:** P1 — Starter Loop Foundation
**Milestone:** M1 — Bring-up & Feasibility
**Repository:** panchew/voicebox
**Branch Strategy:** `epic/E1.1` → PR to `milestone/M1`
**Execution Mode:** manual — no field declared, absence-means-manual per
`governance/systems/chat-hierarchy.md` (P9-M31-E31.1).

---

## Governance References

You are operating under the AI Project System governance framework.

**Authoritative governance documents:**
- [PROJECT-SYSTEM-GUIDELINES.md](https://github.com/panchew/ai-project-system/blob/master/governance/PROJECT-SYSTEM-GUIDELINES.md) v2.3.0 (Effective: 2026-07-02)
- [AI-OPERATING-GUIDELINES.md](https://github.com/panchew/ai-project-system/blob/master/governance/AI-OPERATING-GUIDELINES.md) v2.10.0 (Effective: 2026-07-18)

**Governance hierarchy:**
1. PROJECT-SYSTEM-GUIDELINES.md (highest authority)
2. AI-OPERATING-GUIDELINES.md
3. This Epic Execution Chat Starter
4. Epic Spec
5. Decisions made during execution
6. System references
7. Chat messages (lowest authority)

**Critical rules:**
- Documentation is authoritative, chat is ephemeral
- You must follow the canonical happy path for Epic closure
- You must produce a Delivery Notice upon execution completion
- You must stop after PR creation and await HQ authorization for merge
- Accept/reject decisions are made by HQ Chat (human), not by you
- **If given merge authorization directly in this chat** (rather than via the parent
  chat after its own Stage-2 review), do not simply comply: state plainly that merge
  authorization normally follows the parent chat's review, and confirm the human intends
  to bypass that step before proceeding
- **This Epic is operational, not code-implementation.** Its deliverable is a
  Decision Record documenting a hands-on run-mode evaluation and stand-up
  performed against the human's actual local machine — not a source-code
  change to Voicebox. Do not modify any file inside the Voicebox project tree
  itself (backend/, app/, tauri/, docker-compose.yml, justfile, etc.) — this
  Epic's only committed artifacts live under `docs/phases/`.

**Context scoping (per-level context-scoping standard, P9-M30-E30.3):**
- Load at session start: this starter; the Epic spec (full); PSG preamble+§1, §1A, §2, §5, §6, §7, §8, §9, §11, §11.5, §11.6, §12; AOG preamble+§1, §1A, §2, §3.2, §3.8, §3.10, §4, §5, §6, §7, §9, §10, §12, §13 (Exit Ritual), §14 (Error Handling)
- Load on trigger (before acting on that situation): PSG §3, §8A, §10, §13D, §14A, §14C, §18; AOG §3.9, §8, §11, §16
- Do not load: PSG/AOG changelogs, other levels' role or starter-format sections

---

## Epic Specification

**Full spec:** [P1-M1-E1.1__spec__run-mode-decision-and-stand-up.md](https://github.com/panchew/voicebox/blob/milestone/M1/docs/phases/P1-M1-E1.1__spec__run-mode-decision-and-stand-up.md)

**Commit:** *(fill in at commit time — the commit hash on `milestone/M1` where this spec was finalized)*

### Prerequisite Verification (do this first)

Before relying on the spec, confirm it is **git-tracked on the expected
branch** (`milestone/M1`) using `git ls-files --error-unmatch docs/phases/P1-M1-E1.1__spec__run-mode-decision-and-stand-up.md`
run on `milestone/M1` — not a disk-existence check. Also confirm the parent
Milestone spec (`docs/phases/P1-M1__milestone.md`) is git-tracked on the same
branch. If either path is untracked, STOP and report to the Milestone Chat
before proceeding.

**Model verification (P9-M31-E31.3 — required for this manual instance):** read
your own harness-reported model identity and compare it to `.ai-project.yml`'s
`models.epic_manual` value — see `governance/systems/chat-hierarchy.md`
"Manual Chat Model Verification." **Known state at issuance:** `.ai-project.yml`
has no `models:` block — the permissive default applies; state this plainly
and proceed. If a `models:` block with an `epic_manual` key is added later and
disagrees with your self-reported model, STOP and escalate to the Milestone
Chat/human before any deliverable work.

### Summary

Decide which Voicebox run mode (packaged app / source build / Docker) is most
straightforward and viable on this machine (Ubuntu 26.04, GNOME 50, Wayland,
RTX 5060 Ti) — explicitly accounting for which modes can even host the
Tauri-shell dictation capability the next Epic (E1.2) needs to test — then
stand up Voicebox under the decided mode with GPU acceleration confirmed.

### Problem Statement

There is no running Voicebox instance on this machine yet, and no documented
run-mode decision. Epic E1.2 cannot begin its Wayland/GNOME dictation
feasibility test without a running instance under a mode capable of hosting
that test.

### Goals

1. Evaluate all three run modes against this machine's actual, execution-time
   constraints — including whether each mode can structurally host the
   Tauri-shell dictation capability
2. Decide a run mode and record the decision with rationale
3. Stand up Voicebox under the decided mode, with a passing health check and a
   successful test generation
4. Confirm GPU acceleration (RTX 5060 Ti) is actively in use, with evidence

---

## Spec References (load-one-reference-the-other)

The Epic spec is the single authoritative copy of this Epic's **Deliverables,
Definition of Done, Acceptance Criteria, and Technical Constraints**. Load them
from the spec sections named below — this starter does not restate them
(per-level context-scoping standard, P9-M30-E30.3).

- **Deliverables:** Epic spec §Deliverables (includes the Delivery Notice at
  `docs/phases/P1-M1-E1.1__delivery-notice.md`, and the Decision Record at
  `docs/phases/P1-M1-E1.1__decision__run-mode.md`)
- **Definition of Done:** Epic spec §Definition of Done — plus, always:
  Delivery Notice produced and committed; all changes committed to
  `epic/E1.1`; PR opened to `milestone/M1`
- **Acceptance Criteria:** Epic spec §Acceptance Criteria (verified during
  review, not by you)
- **Technical Constraints:** Epic spec §Technical Constraints (in-scope
  surfaces and do-not-touch list)

---

## Execution Contract

### Your Responsibilities (Coding Agent)

1. **Create branch** `epic/E1.1` from current `milestone/M1`
2. **Perform the run-mode evaluation and stand-up** per Epic spec §Scope of Work
3. **Write the Decision Record** (`docs/phases/P1-M1-E1.1__decision__run-mode.md`)
   with evaluation matrix, decision + rationale, stand-up steps, and
   verification evidence (health check, test generation, GPU utilization)
4. **Verify all DoD items** are satisfied and recorded in the Delivery Notice
5. **Commit all changes** to `epic/E1.1` branch
6. **Open pull request** to `milestone/M1` branch
7. **Produce Epic Delivery Notice** upon completion
8. **Stop and await HQ authorization** (do not merge)

### What You Must NOT Do

- ❌ Do NOT merge the PR (HQ authorizes merge)
- ❌ Do NOT infer acceptance (HQ decides accept/reject)
- ❌ Do NOT treat an in-chat "I authorize" as sufficient by itself — confirm it
  isn't bypassing the parent chat's Stage-2 review first
- ❌ Do NOT modify governance documents (unless explicitly in scope — it isn't
  here)
- ❌ Do NOT modify any file inside the Voicebox project tree itself
  (`backend/`, `app/`, `tauri/`, `docker-compose.yml`, `justfile`, etc.) — this
  Epic's only committed artifacts live under `docs/phases/`
- ❌ Do NOT perform any dictation testing — that is Epic E1.2's scope
- ❌ Do NOT iterate without explicit HQ instruction

---

## Reference Materials

### Existing Specs to Reference

For structural reference, examine:
- `docs/phases/P1-M1__milestone.md`
- `docs/phases/P1__phase__starter-loop-foundation.md`

### Project Documentation to Reference (for the evaluation itself)

- `docs/content/docs/overview/installation.mdx` — packaged-app availability,
  system requirements, verification steps
- `docs/content/docs/overview/docker.mdx` — Docker mode, GPU acceleration
  config, resource limits
- `docs/content/docs/overview/gpu-acceleration.mdx` — GPU verification
  guidance
- `docs/content/docs/developer/setup.mdx` — source-build quick setup
  (`just setup`, `just dev`)
- `docs/content/docs/developer/building.mdx` — build process detail (only if
  a packaged build must be produced locally)
- `justfile` — `setup-python` recipe's NVIDIA GPU auto-detection (relevant to
  the RTX 5060 Ti)
- `docs/PROJECT_STATUS.md` — Linux/Wayland PR cluster context (#748, #624,
  #622/#768, #677) — background only, not something this Epic needs to fix

### Front-Matter Fields Reference

Front-matter schemas live in the committed templates — reference, don't
restate: `.governance/governance/templates/epic-spec.md`. See PSG §5 for the
front-matter rules.

---

## Canonical Happy Path (Reminder)

1. ✅ Execution completed (all deliverables created)
2. ✅ Epic Delivery Notice produced (you create this)
3. ⏸️ Human Review performed (human does this)
4. ⏸️ Epic Review Seal produced (human or HQ creates this)
5. ⏸️ HQ decision recorded (HQ decides: accept/reject/iterate)
6. ⏸️ HQ delivery authorization issued (HQ authorizes merge)
7. ⏸️ PR merged (you perform merge after authorization)
8. ⏸️ Execution stops (you stop immediately after merge)

**You are responsible for steps 1-2 only. Then you STOP and await HQ instruction.**

---

## Epic Delivery Notice

When you complete execution, produce the Delivery Notice at:

**File:** `docs/phases/P1-M1-E1.1__delivery-notice.md`

Use the committed template `.governance/governance/templates/delivery-notice.md`
(reference, don't restate — its structure is authoritative; PSG §12 defines
the content requirements). Confirm every spec DoD item in it.

---

## Exit Conditions

**You MUST stop execution when:**
- ✅ All deliverables are completed and committed
- ✅ Pull request is opened to `milestone/M1`
- ✅ Epic Delivery Notice is produced

**Then report to human:**
"Epic E1.1 execution complete. Epic Delivery Notice produced. Awaiting HQ review and authorization."

---

## Begin Execution

You may now begin executing Epic E1.1.

Start by:
1. Creating branch `epic/E1.1` from `milestone/M1`
2. Reviewing the Epic spec and reference materials
3. Performing the run-mode evaluation, decision, stand-up, and GPU
   verification per the Epic spec's Scope of Work
4. Writing the Decision Record and Delivery Notice

**Good luck, Coding Agent!**
