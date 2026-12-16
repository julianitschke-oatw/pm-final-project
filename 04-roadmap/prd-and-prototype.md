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
- **One thing your PRD makes explicit that a vague brief would have missed:** Export is gated on verification. A figure must have a source, an evidence-type label and a last-updated date. A vague brief ("let funders export figures") would have made export easy to ship, so faster sharing could have spread unverified numbers.
- 
## Prompt-to-prototype sprint
- **Where the prototype revealed a gap in your PRD logic (what you updated):** When the prototype was built, it didn't let the user download if no source. I updated the logic to instead be "export with note" to flag what is missing.
- **Your prototype, as a link or a screenshot:** https://github.com/julianitschke-oatw/pm-final-project/blob/290583526997a108a258d4b393b83f69947e7c28/04-roadmap/Impact-Hub-Prototype.html
