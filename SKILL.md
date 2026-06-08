---
name: sol-narrative-audit
description: >
  Runs Carrara's talent / employer-brand narrative audit on any client and scores it across five
  dimensions (Distinctiveness, Magnetism, Credibility, Coherence, Activation) on a three-tier
  traffic-light maturity scale, with evidence bullets explaining why each dimension sits where it does.
  Trigger whenever Sol wants to assess, audit, score, benchmark, or diagnose a company's narrative,
  employer brand, talent story, or external/internal messaging — for a new client during onboarding or
  an existing one. Also trigger for "run the narrative audit on [client]", "score [client]'s narrative",
  "how mature is [client]'s employer brand", "narrative scorecard", "where does [client] stand on
  narrative", "audit how [client] shows up", or any request to ingest a company's surfaces and grade the
  story. Use even when Sol doesn't say the word "audit" but is clearly asking where a client stands on
  their narrative.
---

# Carrara Narrative Maturity Audit

This skill turns Carrara's narrative work from intuition into a repeatable diagnostic. Given a client
(new or existing), it ingests their internal and external surfaces, scores the narrative across five
dimensions on a three-tier maturity scale, and explains the reasoning with concrete evidence. The output
is a clean Doc the team can react to internally and, when polished, walk a client through.

The point is not a precise number. A number invites "how did you get 2.1?" and false precision. The point
is a defensible **stage** per dimension, backed by specific evidence (a real quote, a missing surface, a
contradiction between two sources), plus the one or two moves that would lift each dimension to the next
tier. That evidence is what makes the score credible and what becomes the cross-sell.

## The scale

Every dimension gets one of three stages, paired with a color:

- 🔴 **Nascent** — absent, self-contradictory, or so generic it could belong to any company.
- 🟠 **Developing** — present and internally consistent, but not yet distinctive or fully proven.
- 🟢 **Mature** — distinctive, provable, and compounding across surfaces. Hard to copy.

## The five dimensions

Score each one. Full definitions, the exact anchors for what Nascent vs Developing vs Mature looks like,
and worked examples from Modal, Sphere, Hinge, Untitled, and Console live in `references/rubric.md` —
**read that file before scoring** so the stages are calibrated against real engagements rather than
guessed.

1. **Distinctiveness** — does it own ground no rival can claim? (The "swap the logo" test.)
2. **Magnetism** — why would the right person actually join (people, mission, or comp and upside), and does the story lean into that real pull while repelling the wrong fit? Plot the client on the Join Triangle.
3. **Credibility** — can every claim be proven, in an authentic (not AI-sounding) voice?
4. **Coherence** — is it consistent across surfaces, durable, and aligned across leadership?
5. **Activation** — does the narrative actually live everywhere it should, or sit idle?

### Hard floors

Three dimensions are load-bearing: **Distinctiveness, Magnetism, and Credibility**. If any of these is
🔴 Nascent, the narrative fails overall no matter how the others score, because a story that is generic,
attracts the wrong people, or can't be believed does no work. Call a floor breach out explicitly in the
exec summary. This also answers the client's inevitable "if we only have one week, what do we fix first?"
— the answer is the lowest-scoring floor dimension.

## Workflow

### Step 1 — Scope and ingest

Confirm the client and pull every surface you can reach. Aim for breadth: the audit's whole value is
seeing all surfaces in one place and catching where they disagree.

**Internal (Slack + Granola + brain):**
- Find the client's Slack channel and Hub canvas (`slack_search_channels`, then `slack_read_canvas`).
  Look for narrative docs, provocation decks, battle cards, candidate pitches, recruiter talk tracks.
- `query_granola_meetings` for narrative / positioning / intake calls. Preserve any `[[n]](url)` citations.
- Try the context graph: `get_project_context`, `list_decisions`, `list_learnings` for the client.

**External (public surfaces — this is where Coherence breaks usually show up):**
- Homepage, product pages, founder note, careers page, every open JD (Ashby/Greenhouse/Lever).
- Company + founder LinkedIn, X, YouTube, podcasts. Press (TechCrunch, Sacra, Upstarts). Glassdoor.
- Use `WebSearch` + `web_fetch`. If a page is client-rendered and `web_fetch` returns an empty shell,
  escalate to the Claude in Chrome tools to render it.

While ingesting, keep a running **fact ledger**: funding number, automation/impact stats, team size,
customer logos, lead investor, taglines. List every value and the surface it came from. Contradictions in
this ledger are the strongest, most concrete evidence you will have for the Coherence score.

### Step 2 — Score each dimension

For each of the five, read its anchors in `references/rubric.md`, decide the stage, and write **3 to 5
evidence bullets** explaining *why* it sits there. Evidence must be specific and traceable: a verbatim
line, a named missing surface, a contradiction between two sources, a real proof point or the absence of
one. "Feels generic" is not evidence; "the homepage tagline 'what an ITSM should be' would work equally
for any IT vendor" is.

For **Magnetism**, also plot the client on the **Join Triangle** (People, Mission, Comp & Upside) and
name the one or two vertices they genuinely pull on, exactly as `references/rubric.md` describes. Lead the
Magnetism section with that placement (for example "Pull: People + Upside, weak on Mission"). A narrative
that claims a vertex the company cannot back is a Credibility problem too.

Then add a **"What amazing looks like here"** line: the taste benchmark for that category from
`references/rubric.md`, stated concretely (with a recognizable example) as the 10/10 bar the client is
measured against. This is the north star that makes the score aspirational rather than just a grade, and
it shows the client what "Mature" actually feels like in their specific category. Finish each dimension
with one or two **moves to reach the next tier**.

### Step 3 — Roll up and stress-test

Set an overall maturity label from the mix of the five (and surface any floor breach). Before finalizing,
run the swap test on the core line (replace the client name with a competitor — if it still reads true,
Distinctiveness is not Mature) and sanity-check that nothing scored Mature rests on an unprovable claim.

### Step 4 — Produce the Doc

Build the scorecard as a **Doc**, following the structure in `references/scorecard-template.md`.
- If a Google Drive / Docs connector is available (a `create_file` tool that writes Google Docs), create
  it there so it lives where the team works.
- Otherwise produce a `.docx` (use the `docx` skill) or, as a lightweight fallback, a `.md` file.
- Save to Sol's working folder and present the file. Keep the prose tight; the evidence bullets carry it.

## A note on honesty

This diagnostic is only safe to put in front of a client because the five dimensions are all things
Carrara can actually move with its own execution. Score what the evidence supports, including when a
client is already Mature on something — a credible audit that hands out a green builds far more trust than
one that manufactures problems. If a surface couldn't be reached, say so rather than guessing its state.
