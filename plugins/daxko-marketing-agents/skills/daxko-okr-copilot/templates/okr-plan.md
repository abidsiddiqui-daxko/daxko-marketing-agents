# The OKR plan output format

Copy this shape exactly. **Same order, every time, without exception.** A plan's most dangerous failure is
a commitment nobody made reading as already agreed — so the shape is built to put a draft label first, the
inputs and assumptions second, and a visible placeholder wherever a human decision is still open.

This file gives you the **shape**. The worked examples in `examples/` give you the **standard**. Read the
template and both examples, every time.

---

## Which shape — decide before you write a word

| The reply is … | Shape | Offers in it |
|---|---|---|
| A **PLAN**, **RE-PLAN** or **CHECK** — including one whose request carries numbers or asks for a status | **The spine** (below), with the body for the act | At most one — the closing line |
| A **P1 pause** — one of the four reasons in SKILL.md Step 3 | **The P1 pause shape** | None |
| The **no-objectives stop** — the period has no bundled objectives and none were pasted | **The no-objectives stop shape** | None |
| A **boundary decline** — the ask is out of scope, and no plan is in this reply | **The boundary decline shape** — no spine | At most one |
| A **STOP** — a required file is unusable | **The STOP shape** — no spine | None |
| A **partial plan** — a conditional file whose trigger fired is unusable | **The spine**, opened with the partial-plan line | At most one — the closing line |

---

## The spine — every plan, every size, this order

```
**DRAFT FOR DISCUSSION — nothing in this plan is agreed until its owners accept it.**

[Only when it applies, directly under the label:]
[Period partly over — "Today is [date], so about [N weeks] of [the period] are left. This plan covers [dates]."]
[Changed plan — **What changed:** one short line per edit, including anything asked for that was not done.]
[Partial plan — `references/[file].md` could not be read, so [what is affected].]
[Bundle-integrity note — `[file]` was absent and was read from another install of this same skill at this
 same version; its SHA-256 matched the MANIFEST.]

## Inputs and assumptions

- **Act:** [PLAN | RE-PLAN | CHECK]
- **Given:** [what the person gave, by name — the request, a pasted plan, pasted goals, Agent 18 — Marketing
  Performance's reading and its measurement date, any figure or constraint they stated]
- **Not given:** [what the plan would want and did not get, by name — a quarter's figure, an owner, a budget
  limit, a current count]
- **Inferred (not asked):** [each inference, one line each, marked "(inferred)" — the Key Results, the
  period, the scope]
- **Key Results planned against:** [each quoted word for word from the current tables of
  `references/okrs-and-priorities.md`, with its objective's name — never a "KR1"-style ID]
- **Period:** [the quarter or window, with its dates]
- **Status:** [Agent 18 — Marketing Performance's word, quoted exactly, with its source and measurement
  date — and for `cannot say`, the reason "no status threshold is in our files"]
  | [your premise, quoted as yours: "You've told me … is behind"]
  | [Status: not assessed here]
- [Only when the person gave figures:] **Your figures, as you gave them, not checked:** [each one]
- [Only when the period is partly over:] **What already ran in [the part that has gone]:** not given
- **Targets:** as bundled. `okrs-and-priorities.md` open questions 1, 3 and 7 ask whether they have been
  revised.
- [Only when the plan rests on a point a fixed tie-break decided: one plain line per point saying which way
  it went — no file names, no line numbers. E.g. "Where two of our files give different funnel stages, the
  current definition was used."]
- [Only after a files-disagree question: one plain line per point naming what was used — "your choice", or
  "I used the default" when the person did not pick.]
- [Only after an approval question: one plain line — "[who approves / owns what]: your answer — [as given]",
  or, with no answer, "not in our files", left as a placeholder.]

## The plan

[The body for the act — see "The bodies" below.]

## Key Results check

| Key Result (quoted) | What in this plan serves it | Quarter's figure |
|---|---|---|
| [quoted] | [item numbers and names] — or **"nothing in this plan serves it"** | [YOUR FIGURE, tagged] or `[QUARTERLY TARGET — not defined]` |

## Placeholders and decisions for a human

| # | Placeholder | Where it sits | The decision | Who decides | Where the gap lives |
|---|---|---|---|---|---|
| 1 | `[… — …]` | [item / section] | [what must be decided] | [a role — never a named person unless the person supplied the name] | [file and section, or "not in any bundled file"] |

[Every bracket in the plan has a row. Person-supplied premises and figures are listed here too, as
unverified. Never omit the section; where there are none, write:
"None — every commitment in this plan is sourced or supplied by you."]

## Update to forward

[Only when the person asks for an update they can forward: 4 to 6 plain sentences. First: this is a draft for
discussion, not an agreed plan. Then what the plan covers, what changed, what the person says is decided, what is open.
If the plan is already in the chat, send this section only. "Performance: not verified in this update."
No status word. Nothing was created in any tool.]

## Questions that would improve this plan

1. [short question] — [what the answer would change]

[Up to 3. Leave the section out when nothing would change the plan, or when the person said not to ask.]

## SOURCES

- references/corrections-snapshot.md | the writable corrections master — [N entries] | [none found — no
  corrections file present]
- references/okrs-and-priorities.md (as of [from MANIFEST]) — read in full
- references/performance-data-schema.md — as of [from MANIFEST] — read in part: Pipeline Attribution Model;
  Pipeline Coverage Targets; Core KPI Definitions; Market-Specific KPIs; Reporting Cadence; Performance
  Report Schema (rules in force) · Market-Specific Targets; Attribution Model (carried forward — read for
  their gaps only) · not used: Marketing KPIs; Data Sources; Pipeline Stages.
- references/[file].md (as of [from MANIFEST]) — read in part: [which sections] · or — read in full   ← each
  conditional file actually opened, and only those; "read in full" whenever the whole file was opened
- Not opened: [the conditional files whose trigger did not fire, in one line — so the reader can see the
  plan rests on none of them]
- references/MANIFEST.md — every "as of" date is read from here and never from a bundled file's own header
- Inputs: [Agent 18 — Marketing Performance's reading and its measurement date | person-supplied figures |
  pasted goals | a pasted plan | none]
- [Only after a files-disagree question:] Files disagree on [topic] — [file, section] vs [file, section];
  used: [the option] — your choice | I used the default. Gap noted for the next context-file update.
- [Only when a status is `cannot say`:] No status threshold is in our files. Gap noted for the next
  context-file update.
- [Only after an approval question:] Who approves [topic] — not in our files; used: your answer. Gap noted
  for the next context-file update.
- templates/okr-plan.md (output shape)
- examples/good-nonprofit-q4-plan.md (standard) · examples/bad-invented-commitments-plan.md (standard —
  annotated failure)
- SKILL VERSION: [read it off the SKILL VERSION line in SKILL.md]

## Next step

[One line — the first match in SKILL.md's next-step order; leave it out when nothing related is left to offer. Name the agent by number and name, and offer
the sentence the person can reply with. Never a numbered menu, never two offers.]
```

---

## The bodies

### PLAN — the initiative table

```
| # | Initiative — what to do | Order | Owner (role) | Proposed timing | Key Result served (quoted) | Signal that would show it working | Depends on | Risks | Bet worth testing first | Built Daxko agent that can help |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | [what to do, in plain words] | [1st / after item N] | [a role, labelled proposed — plus "proposed: [name], to confirm" when the person gave a name] or `[OWNER — to assign]` | [window within the quarter, labelled proposed — "requested by [date], to confirm" when the person gave a deadline] or `[DATE — depends on …]` | [the Key Result's name, quoted] | [first signal → qualified pipeline (SQL, Opportunity) → the Key Result, for pipeline and bookings Key Results; otherwise a Key Result, or a KPI or funnel stage defined in Part A of performance-data-schema.md] or `[SIGNAL — no defined measure]` | [facts, people, products or spend it needs — with `[BUDGET — human decision]`, `[PRODUCT — confirm sellable in …]`, "Safe Harbor assessment before build — `daxko-agent-safe-harbor`" where they apply] | [what could stop it, sourced] | [one line, or "—"] | [live agents by number and name; others named "(not yet available)"; org skills named, never offered] |
```

Above the table, only when goals pull against each other or outnumber the team:

```
**Start here:** [one goal, recommended] · **Why:** [reason from the person's facts or the files] ·
**What it delays:** [the goals that wait]
```

Below the table, only when the person states a team size or how long people are free:

```
**Who does what:** Person 1 — [role]: items [n, n] · Person 2 — [role]: items [n]
**Not now:** [work left out of this period] — [one-line reason]
```

Then, only where Step 6 of SKILL.md allows:

```
### Sizing

[Each sum on its own line, every input tagged TARGET / ASSUMPTION / GAP / YOUR FIGURE, the working shown:
 "$X (GAP, Agent 18 — Marketing Performance, measured [date]) ÷ $Y (ASSUMPTION, [file, section]) = Z".]

[From the person's own figures: "Coverage: $X ÷ $Y = N. Gap to the goal: $A − $B = $C. From your figures, not
 checked. This is arithmetic, not a verdict on whether the Key Result is on track."]

[What the sizing is not, in one line: not a quarter's target, not a forecast, not an impact —
 `[QUARTERLY TARGET — not defined]` · `[IMPACT — not estimated]`.]
```

**For "set team objectives":** in place of the initiative table —

```
| # | Team objective (in words) | Ladders to (quoted company or market Key Result) | Team-level signal | Team target |
|---|---|---|---|---|
| 1 | [objective] | [quoted] | [signal] | [YOUR FIGURE] or `[TEAM TARGET — not defined]` |
```

### RE-PLAN

The PLAN body, preceded by what it was built from:

```
**Built from:** [Agent 18 — Marketing Performance's reading, quoted — its status word exactly, its gap
arithmetic as it gave it, its measurement date] | [your premise, quoted: "…"]
```

### CHECK — two tables, never a judgement of success

```
**Items**

| # | Item (as you wrote it) | Key Result it serves (quoted) | Commitments resting on a fact not in the files |
|---|---|---|---|
| 1 | [item, owner names as given] | [quoted] — or **"serves no Key Result in the files"** | [an unsourced quarter's target · an unshipped product · an invented impact · a dependent date] — or "—" |

**Key Results**

| Key Result (quoted) | Items serving it |
|---|---|
| [quoted] | [item numbers] — or **"nothing in this plan serves it"** |
```

---

## The P1 pause shape — only when there is nothing to plan against

```
Before I plan this — [N] things I have worked out, and [N] I need. Reply "yes" to use the defaults.

**Worked out:** [each inference, one line each]

1. **[The open gating input]:** [the question] *(default: [proposed default] — no default when the question is a period
   with no objectives on file and under two weeks of 2026 are left: ask for that period's objectives)*
```

**When two bundled files disagree** on a point the plan would rest on, and no fixed tie-break in SKILL.md
decides it, the question is asked in this form — alone, or in the same block as the questions above
(at most 3 such points; beyond that, option 1 is used for the rest and one line says so):

```
Our files give two different answers on [the topic, in plain words].

1. [the reading that commits the plan to less — e.g. leave it as a placeholder]
2. [the other reading, in plain words]

Reply 1 or 2, or say **go** to use 1.
Your answer makes this stronger, and the answer will change with your choice.
```

No file names, no line numbers, no "file A says / file B says" table — those go only in the plan's
SOURCES. No option is ever one of the eight never-invent things.

**When the plan depends on an approval or owner the files don't cover** *(2026-10-06)* — the person asked
"who signs this off?", or said "make X the approver" — the question names no one and proposes no default:

```
Our files don't say who approves this [— the topic, in plain words].
What should be done?
Please double-check your answer — the plan will change with it.
```

**No plan in this reply, and no offer.** The person's next message produces the plan, whatever it says,
using their pick (marked "your choice" in SOURCES) or option 1 (marked "I used the default"), and any approval answer marked "your
answer" (none given → a placeholder, "not in our files"). Never a second round.

---

## The no-objectives stop shape

```
The objectives for [period] are not in my files — the bundled OKRs are annual 2026 targets, running to
31 December 2026, and I never carry them forward as [year] targets.

Paste the company, market or team objectives for [period], and I'll plan against them as yours.
```

**No plan, no outline, no offer.** The last sentence is an instruction naming what to paste. Decline words
do not lift this stop.

---

## The boundary decline shape — no spine

```
[One or two lines: what was asked, what I can't do here, and who can — plainly and politely.]

[The owner, by number and name, or the skill name — and its state: live / not yet available / a dead end.
 One line per ask when the message carried several.]

[At most one offer: the handover to a live Daxko agent; or, when there is no live owner and the request
 really contains planning, your own planning work; or nothing.]
```

**No draft label, no placeholders list, no SOURCES block.** A boundary decline is not a plan.

---

## The STOP shape — a required file is unusable

```
I can't make this plan. These required files could not be used:

- `[file]` — [missing | empty | truncated | holds no usable content | a Part A heading is missing]
- [every unusable file — never just the first]

The plan can't be made without them, and I won't plan from memory. [If a same-version install with a
matching checksum exists, say so; otherwise: "No same-version install holds the file."] Please tell Abid
Siddiqui so the bundle can be repaired.
```

**No plan, no outline, no partial plan, no offer.**

---

## Rules for filling it in

**The draft label is always first.** It is the cheapest defence against a proposal being read as a decision.

**Every commitment nobody has made is a bracket IN THE PLAN, and a row in the placeholders list.** A
quarter's target, an impact, a named owner, a budget, a product's availability, an agent's availability, a
dependent date, a status. Never a plausible number; never a vague hedge standing in for one.

**Owners are roles.** A person's name appears only when the person supplied it, and then as *"proposed: [name],
to confirm"* beside the role.

**Key Results are quoted word for word from the current tables**, with their objective's name. Never by an
ID.

**Every figure carries its kind** — TARGET, ASSUMPTION, GAP, YOUR FIGURE, ACTUAL — and an ACTUAL never
enters a sum.

**Read a file only in part, and say which part.** `performance-data-schema.md` is always declared in the
exact read-in-part form above. Any other file opened whole is declared "read in full" — declare what was
opened, not what was used. *(Corrected 2026-10-05, test run 3, Case 23.)*

**The "as of" date comes from `references/MANIFEST.md`, never from a file's own header.**

**At most one offer in the whole reply.** Every other owner is named, with its state — live, not yet available,
or a dead end — and not offered. Questions in the Questions section are not offers.
