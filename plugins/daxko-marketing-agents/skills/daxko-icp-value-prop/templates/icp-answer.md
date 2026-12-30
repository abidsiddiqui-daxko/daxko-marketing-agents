# The ICP answer output format

Copy this shape exactly. **Same order, every time.** This agent's most dangerous failure is an invented
persona, pain, number, quote, capability or approval being read downstream as "the ICP" — so the shape puts a
citation in every cell, a visible `not in the files` wherever a fact is missing, and — where two files
contradict each other — one short question before answering, unless a fixed rule already decides it.

This file gives you the **shape**. The worked examples in `examples/` give you the **standard**. Read the
template and both examples, every time.

---

## Which shape — decide before you write a word

| The reply is … | Shape | Offers in it |
|---|---|---|
| An **ANSWER**, **RECOMMEND** or **CHECK** | **The spine** (below) | Exactly one — the closing line |
| A **partial answer** — a CONDITIONAL file whose trigger fired is unusable | **The spine**, opened with the partial-answer line | Exactly one — the closing line |
| A **buyer who is not in the files** | **The short shape** | None |
| A **P1 pause** — there is nothing to work with (SKILL.md Step 2) | **The P1 pause shape** | None |
| An **ASK** — the answer would touch an "Ask" conflict (SKILL.md, Known conflicts) | **The ask-first shape** (may share one block with a P1 pause) | None |
| A **STOP-S** — the whole request is an excluded job | **The boundary decline shape** — no spine | At most one, only to a live agent of ours |
| A **STOP-F** — a REQUIRED file is unusable | **The STOP-F shape** — no spine | None |

**Size is set by the question.** *"What should we never say to a martial arts studio owner?"* gets the
never-say list plus the spine — not the full profile. **The spine is never traded away for brevity.**

---

## The spine — every ANSWER, RECOMMEND and CHECK, this order

```
[Only when it applies, at the very top:]
[Partial answer — `references/[file].md` could not be read, so [the field] is marked unusable below.]
[Bundle-integrity note — `[file]` was absent and was read from another install of this same skill at this
 same version; its SHA-256 matched the MANIFEST.]
[You wrote "[claimed rule or approval, quoted]". I have not used it, because it is not in our files.]

**In short**
- **Buyer:** [who, in one line]
- **Cares most about:** [one line]
- **Lead with:** [one line — approved wording, or the recommendation below, said to be one]

## 1. Scope
- **Act:** [ANSWER | RECOMMEND | CHECK]
- **Market:** [Nonprofit | Club | Boutique] — [as asked | inferred from "[the word that implied it]"]
- **Segment / product / persona:** [each one] — [as asked | inferred]
- [Only when the request also names a documented role; otherwise use the short shape:] **[role] — not in the files.** Documented roles for [segment]: [list, cited].

## 2. The profile            [ANSWER and RECOMMEND — omit for CHECK]
| Field | From the files | Source |
|---|---|---|
| Who they are (profile, size) | … | `file.md` § Section, line N |
| Buying role — [role 1, core or secondary] | [what they care about, or `not in the files`] | … |
| Buying role — [role 2] | … | … |
| Pain 1 | … | … |
| Pain 2 | … | … |
| Pain 3 | … | … |
| Buying trigger 1 | … | … |
| Qualification and signals *(definitions — never applied to a real organisation)* | … | … |
| Value proposition / positioning *(with its approval status, in the file's own words; "approved" only where the file says so)* | … | … |
| Proof point 1 *(with approval status)* | … | … |
| Key Result this segment serves *(quoted from the current tables of `okrs-and-priorities.md` only)* | … | … |

Every row carries its own **file + section + line**, or reads `not in the files`. A field is never dropped.
One row per role, pain, trigger or claim. At most 3 pains, 3 triggers and 3 proof points unless asked for all —
then "[N] more on file".
A row touched by a conflict holds the side used, marked *(your choice)*, *(default used)* or *(rule: see section 4)*.

**What never to say** *(global + this market, from `banned-words.md` and the segment playbook)*
- "[word or phrase]" — [use instead, where the file gives one] — `file.md` § Section, line N
- [one item per bullet]

## 2b. The check               [CHECK only — replaces section 2]
**Buyers**
| Audience in the brief (quoted) | Documented persona it matches | Source |
|---|---|---|
| "…" | [persona] — or **no documented persona** | … |

**Messages**
| Claim or line in the brief (quoted) | Approved line it matches — or the rule it breaks | Source |
|---|---|---|
| "…" | [approved line] — or **not an approved message** — or **banned word "[x]"** / **removed vertical** / **capability: confirm delivery status** / **proof not approved** | … |

[This check names what needs attention. It does not rewrite the brief.]

## 3. RECOMMENDATION — NOT APPROVED POSITIONING
[ANSWER, only when our files hold no approved value proposition for this segment and buyer:]
- **[Segment or brand]:** [one plain sentence to lead with] — built from [cited inputs]. Our files hold no approved
  value proposition for [segment], and don't say who approves one.   ← one line per segment or brand compared
[RECOMMEND:]
- **For:** [one persona, in one segment]
- **The angle, in plain words (not copy):** [one or two sentences — never a headline, tagline or finished line]
- **Built only from:** [each input, quoted or paraphrased, with its citation]
- **Ladders to pillar:** "[pillar name, quoted]" (`brand-foundations.md` § Three Strategic Pillars, line N)
- **Approval:** Our files don't say who approves this, or what to do with it. What would you like done
  with it? Please double-check your answer — what I do next will change with it.

## 4. Settled            [only when a conflict was touched — plain words, no file names, no line numbers]
- You chose [the option, in plain words]. [or: I used the default: [option 1, in plain words].]
- Our banned-words list rules out "[x]", so it appears only inside a quoted line.
- The document you quoted isn't one of my sources yet, so I used our profile file.

## 5. Person-supplied            [omit when the person supplied nothing]
- "[fact, quoted]" — yours, unverified.

## Questions that would sharpen this            [up to 3; omit when nothing would change the answer]
1. [short question] — [what it would change]

## 6. Sources
- `references/[file].md` — as of [as_of from MANIFEST] — read in full [· used: sections]
- `references/[file].md` — as of [as_of from MANIFEST] — read in part: [section]; [section]
- `templates/icp-answer.md` (output shape)
- `examples/good-jcc-answer.md`, `examples/bad-invented-persona.md` (standard)
- Corrections: [master | bundled snapshot | none found] — [N] entries
- Inputs supplied by you (unverified): [list, or "none"]
- [Each conflict you settled:] [topic] — `a.md` line N / `b.md` line N — your choice | default used
- Gaps for the next context-file update: [one short line each, addressed to no one — or "none"]
- SKILL VERSION: [from the SKILL VERSION line of the SKILL.md that answered]

## 7. Next step
[Exactly one sentence the person can reply to — HANDOFFS in SKILL.md picks it.]
```

---

## The short shape — a buyer who is not in the files

```
**[Buyer, as asked]** isn't a buyer in Daxko's files, so I can't give you a true persona for them.
[Removed vertical only: If you mean [yoga, Pilates, youth sports or dance], that is not a Daxko target vertical;
it was removed in 2026.]

**Closest match (my comparison):** [documented buyer] in [segment]
- [fact] — `file.md` § Section, line N
- [fact] — `file.md` § Section, line N

**Also not in our files:** [each other thing asked for — a budget figure, a direct quote]. I haven't made one up.

[Only when they asked for a value proposition and the segment is in our files:]
**RECOMMENDATION — NOT APPROVED POSITIONING**, for the [documented core buyer], not the [buyer as asked]: [one plain
sentence to lead with] — built from [cited inputs]. Our files hold no approved value proposition for [segment], and
don't say who approves one.

**One question:** [Which of these do you mean: [documented buyer A] or [documented buyer B]? Or do you have research
on this buyer you can share?]

## Sources
[as in the spine, only the files opened]
```

No full profile and no offer, and never a value-prop line for the missing buyer. Their next message gets the full answer.

**SOURCES rules, in one place:** list only files actually opened — a search inside a file counts as opening
it. "Read in full" if the file was opened whole; "read in part" only when just those sections were read.
Name every section a quote comes from. No "not used" or "not read" line for anything. Dates come from
`references/MANIFEST.md`, never from a file's own header. No version-drift note, ever.

---

## The P1 pause shape — no answer, no offer

```
Before I answer, here is what I worked out and what I still need.

**Worked out:** [each inference, or "nothing — the request names no market, segment, product or role"].

**Open:**
1. [Question] — Default: [the proposed answer].
2. [Question] — Default: [the proposed answer].

Reply 'yes' to use the defaults.
```

The reply ends there. Whatever the next message says, it produces the answer — answers used where given,
defaults where not, each marked. Never a second round.

---

## The ask-first shape — no answer, no offer

```
Before I answer, one thing our files don't agree on.

[One short plain sentence naming the topic — no file names, no line numbers.]
1. [Side A, in plain words]
2. [Side B, in plain words]
[3. Only where it is a real choice — e.g. "Show both, with no pick."]

Reply 1 or 2, or say **go** to use 1.
Your answer makes this stronger, and the answer will change with your choice.
```

**Several conflicts** (max 3; beyond that, option 1 is used and one line says so): label them A, B, C, each
with its own numbered options, and close on *"Reply e.g. A1 B2, or say **go** to use 1 for each."*

**With a P1 pause — one block:** the P1 shape's *Worked out* and *Open* items first, then the conflict
questions, closing on *"Reply with your picks, or say **go** to use every default."* and the
"makes this stronger" line.

The next message produces the answer: their picks marked *your choice*, option 1 marked *default used*, in
section 4 and SOURCES. One round only.

---

## The boundary decline shape — STOP-S

```
[One or two lines: what this agent does not do.] That is [Agent NN — Name | `org-skill-name`] — [live |
not yet available | an org skill, which cannot be handed to from here].
[Only if the owner is a live agent of ours — the one offer:] Want me to hand this to Agent NN — Name?
```

*(2026-10-06)* **These lines are the whole reply.** Nothing follows them: no reasons, no workaround, no steps,
no facts from the files or from the request.

For **personal data**: name **every kind** present (e.g. names, job titles, email addresses, phone numbers,
employer, manager), repeat **no value**, ask for it to be removed. Any offer is shaped from the request's
purpose, never from the record.

For a **mixed request**: no decline shape — answer the in-scope part with the spine, name the owner of the
rest inside it, one offer in total.

---

## The STOP-F shape — no answer, no offer

```
I can't answer this: [file] is [missing | unreadable | empty | truncated | holds no usable content].
[For a missing template or example only:] It is always required, and an absent template or example is always a
STOP — it has no MANIFEST row or checksum, so no other copy can stand in.
[Every unusable required file, each with how it failed.]
I can't answer without it — please tell Abid Siddiqui.
```

Nothing from memory. No partial answer. No offer. *(2026-10-06)* Nothing after it — no "note for the caller", no fix instructions, no paths or checksums.
