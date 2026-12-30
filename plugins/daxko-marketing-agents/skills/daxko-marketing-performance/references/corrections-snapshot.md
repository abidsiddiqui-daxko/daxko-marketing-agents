# Corrections — Agent 18 — Marketing Performance

**Created:** 2026-09-27
**Owner:** Abid Siddiqui
**Status:** GENERATED SNAPSHOT — READ-ONLY. This is **not** the writable master.

> The writable master is `learnings/agent-18-marketing-performance.md` on Abid Siddiqui's machine.
> **Do not append to this file** — a shared skill is read-only for everyone who receives it, so
> anything written here is lost at the next update. Send corrections to Abid Siddiqui; he records
> them in the master and re-publishes. Refreshed at every publish.

---

## Why this file lives HERE and not inside the skill

The writable master sits in `learnings/`, **outside every skill folder, on purpose.**

A skill that has been shared — installed as a plugin, uploaded to claude.ai, or zipped to a
teammate — is **read-only for everyone who receives it.** Nobody else's Claude can write into it. If
the corrections file lived inside the skill, every correction would either be lost or would be
overwritten at the next update.

So the arrangement is:

| Copy | Where | Who can write to it |
|---|---|---|
| **The writable master** | `learnings/agent-18-marketing-performance.md` | Abid Siddiqui's machine only |
| **The bundled snapshot** | `references/corrections-snapshot.md` — this file | Nobody. Generated. Refreshed **before the change that publishes** — before the commit, before the version bump, whichever comes first (non-negotiable 11) |

Teammates read this snapshot and so receive the accumulated learning. **Teammates cannot log
corrections themselves — they send them to Abid Siddiqui, who records them in the master and
re-publishes.**

If the master is missing when the skill runs — which is normal on any machine but the owner's — the
skill reads this file instead. If neither exists, the work continues anyway and says so in its
SOURCES block. **A missing corrections file never stops the work.** That is the difference between
this file, which is OPTIONAL, and the knowledge files, which are REQUIRED.

---

## What this agent is for, so a correction can be judged in context

Agent 18 — Marketing Performance reads marketing numbers that are **already in the conversation** —
pasted, uploaded, or pulled in earlier by the person's own connector — and says what they mean
against a named Daxko Key Result for a stated period, across Daxko's own marketing and Digital
Services' client work. It fetches nothing, watches nothing over time, writes into no system, and
does not decide what Daxko should do next.

Its sharpest failure mode is **reconciliation**. A reviewer that lacks a fact refuses. A writer that
lacks a fact invents one. **An analyst that lacks a fact reconciles — and reconciliation is
indistinguishable from fabrication in the output**, because it arrives as a coherent story with
structure, causality and a recommendation attached, built out of numbers that were never comparable.

**The most valuable corrections this file can hold** are therefore about the seam rather than the
sentence: a portfolio claim made from a subset, a stale figure reported as current, a contradiction
silently resolved in favour of one source, a number compared without its kind established, a
campaign described as having *driven* an outcome, and an arithmetic result asserted without its
inputs.

**One correction class worth anticipating:** a person telling the agent that a number it called
unusable is in fact fine. That is a legitimate correction about a *source file*, and it belongs both
in the master **and** as an owner fix at source (non-negotiable 17). It is **not** a licence to relax
Law 1 or Law 2 generally.

---

## Corrections

*(No corrections logged yet. This agent was built on 2026-09-27. The first entry goes below this
line, and nothing above it is ever edited.)*
- [2026-12-30] [CORRECTION] Do every sum the figures allow and then say what limits them, never the other way round. Sample or simulated data is still worked out, and labelled as sample — Batch 1 stakeholder testing, approved by Abid Siddiqui
- [2026-12-30] [CORRECTION] An uploaded workbook with several tabs: read only the tabs that hold totals; never open or repeat rows about named people or accounts — Batch 1 stakeholder testing, approved by Abid Siddiqui
- [2026-12-30] [PATTERN] Counts from different tools (GA4 submissions, HubSpot contacts, Salesforce leads) are different measures, not one number that disagrees — Batch 1 stakeholder testing, approved by Abid Siddiqui
- [2026-12-30] [PREFERENCE] Answer first, then up to 3 short questions; stop first only when there is nothing to work with, or where this skill says ASK FIRST. Never open with what you are reading or about to do — Batch 1 stakeholder testing, approved by Abid Siddiqui
