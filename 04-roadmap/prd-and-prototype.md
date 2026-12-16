# PRD & Prototype Sprint (Module 4)

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md`, part of your submission.
> Do the lab in the **Module 4 · Lab 2 Guide** (linked from the Module 4 deck), then click **Copy as Markdown** and paste over this file, or click **Download .md** and upload the file here. Commit it either way.
> It deepens the top feature from your `roadmap-prd-prototype.md`.

## Pick & scope with MoSCoW
- **The "Now" feature you are scoping (name and one-line core description):** I5 One-Click Figure Export: a funder copies or exports any figure, with its source, evidence-type label and last-updated date, into a memo, proposal or board deck in one click.
- **Your finalized Must-Haves (after overriding the AI):**
  1. An export button on every metric card.
  2. Every export includes the figure, its source, its evidence-type label (causal, correlational or anecdotal) and its last-updated date. Any item that is missing is shown as "MISSING".
  3. A figure that is missing its source or other verification can still be exported, but the export includes a footnote flagging what is missing and that the figure should be verified before it is cited.
  4. Every export click is tracked, so we can measure the primary metric (13% to 25% of funder sessions ending in an export or share).
- **What you demoted from Must to Should or Won't, and why:**
  - Should: export several figures at once, and export as a PDF or slide snippet. The pilot only needs one figure to leave the Hub in one click.
  - Won't: custom funder-branded reports (that is I8, already cut) and editing a figure before export, which would change a number O@W has verified.

## Generate your Simplified PRD
- **One thing your PRD makes explicit that a vague brief would have missed:** Export is never blocked, but it is never silent about what is unverified. A figure missing its source, evidence type or date can still be exported, and the export carries a footnote saying what is missing and that it should be verified before citing. A vague brief ("let funders export figures") wouldn't say what to do with an unverified figure: it would either block funders from sharing, hurting the primary metric, or let an unverified number travel with no warning.

## Prompt-to-prototype sprint
- **Where the prototype revealed a gap in your PRD logic (what you updated):** Building the unverified state showed that a footnote inside the copied text isn't enough, because the funder only sees it after they paste. I updated the PRD so the card warns before export (the button reads "Export with note" and states what is missing), the footnote is added to the copied text, and an optional "Request verification" action notifies the O@W data owner.
- **Your prototype, as a link or a screenshot:** `Impact-Hub-Prototype.png` (clickable version: `Impact-Hub-Prototype.html`)
