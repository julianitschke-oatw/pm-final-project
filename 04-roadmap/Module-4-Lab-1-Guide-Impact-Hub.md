# Module 4 · Lab 1: Build a dynamic, clickable feature roadmap (Impact Hub)

**Product School · Product Management · Individual · ~25 min**

Score the Impact Hub backlog with **Effort vs. Value**, use an LLM for a fast baseline, then apply your own M2/M3 evidence to override the numbers and produce a defensible **Now / Next / Later** roadmap. Your research-backed judgment should beat the AI's generic scoring every time.

> **Note:** The M3 numbers referenced in this guide come from the fake, illustrative data in your Module 3 lab. They are not real O@W results.

---

## Your project path: Impact Hub (own scenario)

**Initiative:** Impact Hub, a single verified view of O@W's hiring, retention and wage-gain outcomes for funders, labeled by evidence type, with source and last-updated date.
**Team and pilot window:** `[EDIT: team size, e.g. 2 engineers + 1 designer + 1 Resource Mobilization lead]` · one-month pilot with 3 funders.
**Goal:** Make it fast for a funder to get a current, verified, intervention-level outcome figure.

---

## Pre-Work · Your strategic anchors

If a feature doesn't move your primary metric, its Value score can't be a 5.

- **Persona (M2), who are you solving for?** Foundation program officer: a program officer at a foundation or corporate funder deciding whether O@W is credible and worth continued investment. Goal: get current, specific proof that O@W is changing employer behavior and moving STARs into better jobs.
- **Primary success metric (M3), your leading indicator:** Share of funder sessions that end in exporting or sharing a verified figure. Baseline 13%; target 25%.
- **Moment of misery (M2), the specific friction blocking the goal:** Funders receive answers and research about our interventions, but not as much about the outcomes or impact of that work. They can't see which intervention produced which impact, so they have to email O@W and wait (a median of 7.5 business days for foundation program officers).
- **Guardrail metric (M3), what must not drop or break:** Share of displayed figures with a verified source, evidence-type label (causal, correlational or anecdotal) and last-updated date stays at or above 95%.

---

## Step 1 · Review: Scan the backlog and set a human baseline

Read the 10 feature proposals below. Before you touch the AI, find **2 to 3 features that look like instinctive "quick wins."** If you have a feature from your M2/M3 labs that isn't listed, add it in the blank row.

| # | Feature | What it does | Origin |
|---|---|---|---|
| I1 | Outcome Snapshot Home | Landing view with one verified headline number each for hiring, retention and wage gains | M3 Funnel |
| I2 | Evidence-Type Label | Badge on every metric: causal, correlational or anecdotal | M1 Hook |
| I3 | Source and Last-Updated Stamp | Every figure shows its source document and the date it was last verified | M2 Journey |
| I4 | Intervention-to-Impact Map | Shows which O@W intervention drives which outcome, side by side | M2 UXR |
| I5 | One-Click Figure Export | Copy or export a figure with its citation into a memo, proposal or board deck | M3 Funnel |
| I6 | Outcome Search | Search by outcome or intervention and return one best answer instead of a document list | M3 Data |
| I7 | Funder Question Tracker | Funders submit an outcomes question and see status and expected response time | M3 Segment |
| I8 | Custom Funder Report Builder | Generate a branded, funder-specific impact report with charts and narrative | Sales / Development |
| I9 | Employer Partner View | Separate dashboard for employer partners with hiring and retention data | Sales / Partnerships |
| I10 | Automated Data Sync from Program Platforms | Live data pipeline from every program platform into the Hub | Engineering |
| I11 | `[EDIT: your own feature]` | `[EDIT]` | `[EDIT]` |

**My instinctive "quick wins" before touching the AI (2 to 3 feature IDs + why):**

- **I2** is easy: we have this info, we just need to add it to each metric.
- **I3** is also easy: we should have this in all methods docs.

---

## Step 2 · Baseline: Prompt your AI baseline

Open Claude (or your LLM), start a new chat, and paste the prompt below. The brackets are already filled with your Strategic Anchors; edit the team-size line first.

```
Act as a Senior Product Manager at Opportunity@Work. Score each feature
for the 'Impact Hub' initiative using the Effort vs. Value framework.

Strategic Anchors:
- Persona: Foundation program officer deciding whether O@W is credible and worth continued investment; wants current, specific proof that O@W is changing employer behavior and moving STARs into better jobs.
- Primary Metric: Share of funder sessions that end in exporting or sharing a verified figure (baseline 13%, target 25%).
- Moment of Misery: Funders get research about interventions but not outcomes, can't see which intervention produced which impact, and must email O@W and wait a median of 7.5 business days for an answer.
- Guardrail: At least 95% of displayed figures carry a verified source, evidence-type label and last-updated date.

Constraints: [EDIT: team size] and a one-month pilot with 3 funders.

For each feature give:
- Value (1 to 5): 1 = negligible impact, 5 = directly moves my Primary Metric
- Effort (1 to 5): 1 = days of engineering, 5 = months / high complexity
- Quadrant: Quick Win / Major Project / Fill-In / Time Sinker
- Rationale: one sentence based on my specific anchors

Be ruthless. Favour the persona's core friction over Sales or Engineering preferences.
Score the following features:
I1 Outcome Snapshot Home: landing view with one verified headline number each for hiring, retention and wage gains
I2 Evidence-Type Label: badge on every metric (causal, correlational or anecdotal)
I3 Source and Last-Updated Stamp: every figure shows its source document and last-verified date
I4 Intervention-to-Impact Map: shows which O@W intervention drives which outcome
I5 One-Click Figure Export: copy or export a figure with its citation into a memo, proposal or board deck
I6 Outcome Search: search by outcome or intervention and return one best answer
I7 Funder Question Tracker: funders submit an outcomes question and see status and expected response time
I8 Custom Funder Report Builder: generate a branded, funder-specific impact report
I9 Employer Partner View: separate dashboard for employer partners
I10 Automated Data Sync from Program Platforms: live data pipeline from every program platform
[EDIT: add I11 if you added a feature]
```

---

## Step 3 · Override: Audit, override and decide

Review the AI's suggestions and **override any score where your M2/M3 research gives you stronger evidence.** Fill in the table (Value and Effort are 1 to 5; Quadrant is Quick Win / Major Project / Fill-In / Time Sinker; Decision is Now / Next / Later / Cut).

| # | Feature | AI Value | AI Effort | Quadrant | Decision | One-line rationale |
|---|---|---|---|---|---|---|
| I1 | Outcome Snapshot Home | 4 | 2 | Quick Win | Now | It puts current proof of hiring, retention and wage outcomes in front of funders without an email, though it doesn't show which intervention caused them. |
| I2 | Evidence-Type Label | 4 | 2 | Quick Win | Now | The 95% guardrail requires it, and the real work is classifying each metric rather than building the badge. |
| I3 | Source and Last-Updated Stamp | 4 | 1 | Quick Win | Now | It covers two of the three guardrail requirements and lets a program officer trust a figure enough to share it. |
| I4 | Intervention-to-Impact Map | 5 | 4 | Major Project | Now (narrow version) | It is the only feature that fully solves "which intervention produced which impact". |
| I5 | One-Click Figure Export | 5 | 2 | Quick Win | Now | This is the action your primary metric counts, so it is the most direct route from 13% to 25%. |
| I6 | Outcome Search | 3 | 4 | Time Sinker | Cut (from pilot) | Returning one "best answer" is hard to get right, and a few filters will do for a pilot-sized set of figures. |
| I7 | Funder Question Tracker | 2 | 2 | Fill-In | Cut (from pilot) | Showing the status of a 7.5-day wait doesn't remove the wait or give funders a figure to export. |
| I8 | Custom Funder Report Builder | 2 | 5 | Time Sinker | Cut (from pilot) | Program officers need verified proof first, and I5 already lets them put it in their own memo or deck. |
| I9 | Employer Partner View | 1 | 4 | Time Sinker | Cut (from pilot) | It serves employer partners, not your persona. |
| I10 | Automated Data Sync from Program Platforms | 2 | 5 | Time Sinker | Cut (from pilot) | Live feeds could display figures nobody has verified, which puts the guardrail at risk. |
| I11 | `[EDIT: your own feature]` |  |  |  |  |  |

Value 4 to 5 counts as high and Effort 3 to 5 counts as high.

- **Where did you override the AI? (feature + old vs. new score + why):**
  - **I4 Intervention-to-Impact Map:** I think the AI overestimated the effort (AI scored Effort 4; new score: `[EDIT]`).
  - **I6 Outcome Search:** I think the AI may have overestimated the impact (AI scored Value 3; new score: `[EDIT]`).
  - **I7 Funder Question Tracker:** I think the AI may have underestimated the value (AI scored Value 2; new score: `[EDIT]`).
- **Did the AI over-value a Sales/Eng request your M2 interviews don't support?** I don't think so.
- **Did it underweight something your M3 cohort/funnel data strongly supports?** Possibly I7 Funder Question Tracker (AI scored Value 2); I think it is worth more than the AI gave it.

---

## Step 4 · Generate: Your Now / Next / Later roadmap

Paste your finalized table into your LLM and ask for a single-file, clickable HTML roadmap. Open it, confirm your **Now** lane reflects your real priorities and the **Cut List** hides the time-sinkers, then screenshot it for your project repo.

| Lane | Features |
|---|---|
| **Now** (one-month pilot) | I5 One-Click Figure Export, I3 Source and Last-Updated Stamp, I2 Evidence-Type Label, I1 Outcome Snapshot Home, and a narrow version of I4 Intervention-to-Impact Map |
| **Next** | Full version of I4 Intervention-to-Impact Map, once the pilot shows the primary metric is moving |
| **Later** | Nothing scheduled; revisit after the pilot decision |
| **Cut list** | I6 Outcome Search, I7 Funder Question Tracker, I8 Custom Funder Report Builder, I9 Employer Partner View, I10 Automated Data Sync from Program Platforms |

- **My "Now" lane (this pilot), the 2 to 3 quick wins I'll build first:** I3 Source and Last-Updated Stamp (Value 4, Effort 1), I2 Evidence-Type Label (Value 4, Effort 2) and I5 One-Click Figure Export (Value 5, Effort 2). I3 and I2 also protect the 95% guardrail, and I5 is the action the primary metric counts. I1 and the narrow I4 follow in the same pilot.
- **What I cut, and the "no" I'm protecting the scope from:** I cut I6, I7, I8, I9 and I10 from the pilot. The "no" is to the requests that don't move the 13% to 25% metric or that put the guardrail at risk: the Custom Funder Report Builder (Sales/Development), the Employer Partner View (Partnerships) and Automated Data Sync (Engineering), which could display figures nobody has verified.
- **Prototype/roadmap screenshot link (paste into your deliverables):** https://github.com/julianitschke-oatw/pm-final-project/blob/130f50380b2714bb860a0b332c681b086e2c0dfa/04-roadmap/Impact-Hub-Roadmap.html)

> **Deliverable:** your Now / Next / Later roadmap is a core artifact in your project repo. You'll reuse the top "Now" feature in Lab 2 to build a prototype.
