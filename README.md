# Working CP drafting with Claude

A free, open **Claude skill** for dry cargo shipbrokers and post-fixture teams. It turns a **clean fixture recap** plus the **base CP** (back-to-back, proforma or last done) into a **working charter party** in Word. The printed form stays intact: struck wording is kept, insertions are in bold italics, and the base CP's own line numbers are preserved. Alongside the CP you get a **one-page review note** listing every point to confirm.

Drafting a working CP by hand takes an experienced person hours per fixture: retyping, striking, cross-checking every recap item and hunting for leftovers from the last fixture. With this skill, Claude does that first pass in minutes. You review the highlighted points instead of retyping the CP.

> **A working CP is a draft for a broker to check.** It does not replace the broker's or operator's check against the recap before the CP goes to the parties.

**Explainer page:** https://saurabhrathore-dev.github.io/working-cp-drafting/

**What's in the repo:**

- `SKILL.md`: the drafting workflow
- `recap-rules.md`: 29 rules for reading a recap (see "What the rules cover" below)
- `house-conventions.md`: your desk's own conventions; fill this in before uploading
- `setup-guide.md`: full setup instructions
- `index.html`: the explainer page

The ready-to-upload skill (these three skill files in the folder layout Claude expects) is `working-cp-drafting-skill.zip` on the [Releases](https://github.com/saurabhrathore-dev/working-cp-drafting/releases) page.

## What it does

- Reads every numbered item of the recap. The recap prevails over the base CP.
- Reproduces the base form (NYPE 1946, NYPE 93, GENCON, proformas…) line by line. Line numbers sit where the form puts them and are never renumbered, even when the base skips numbers.
- Strikes and retains wording that doesn't apply. Typed insertions go in **bold italics** and points to confirm are highlighted in yellow.
- Edits Word base CPs in place (no retyping). It reads strikes and typed insertions from PDF base CPs.
- Carries the rider over word for word and amends only what the recap touches. Recap terms with no matching clause become new rider clauses.
- Never carries the earlier fixture's hire, bank details, brokers or dates into the new CP, and searches the output for leftovers.
- Produces a one-page review note with the recap in brief, numbered points to confirm, and back-to-back gaps and warnings.

## What the rules cover

`references/recap-rules.md` holds what we learned from comparing machine drafts with experienced brokers' drafts and with a professional CP-checking desk's query sheets. Examples:

- Recap wording **replaces** the base wording it covers. It is never merged with it.
- "– AS PER CP" / "– AS PER HEAD CP" are negotiation notes, not CP text.
- "– OK" means agreed. "– AS PER BTB CP" means refused, so the base clause stands.
- Recap placeholders ("account details to be given", "MV “ ”") never become CP wording.
- Every word must trace to the base CP or the recap, both ways.
- NYPE trip-charter checklist: fumigation wording, "a period of", dry-docking N/A, "Decks".
- Housekeeping: signature blocks, the rider title, the clause range line, headers and footers.

## Quick start

1. Download `working-cp-drafting-skill.zip` from the [Releases](https://github.com/saurabhrathore-dev/working-cp-drafting/releases) page.
2. Optional but recommended: unzip it, fill in `working-cp-drafting/references/house-conventions.md` with your firm's name and defaults, then zip the `working-cp-drafting` folder again (zip the folder, not the files inside it).
3. In Claude (claude.ai or the desktop app), make sure **Code execution and file creation** is on under Settings → Capabilities.
4. Go to **Customize → Skills → + → Create skill → Upload a skill** and upload the zip.
5. Start a chat, attach the clean recap and the base CP, and ask: *"Draft the working CP from this recap."*

Full instructions, including optional automation from an ops mailbox, are in [setup-guide.md](setup-guide.md).

## Confidentiality

The skill runs inside **your own** Claude account. Recaps and CPs you give it are not shared with this repository or with anyone else who uses the skill. Please **don't open issues or pull requests that contain real recaps, CPs, party names or figures**. Anonymise any example first.

## Contributing

Found a recap pattern the rules miss? Open an issue or pull request with an **anonymised** example of the recap wording, what the draft did and what it should have done. New rules are most useful when they are general ("a recap that says X means Y"), not tied to one fixture.

## Licence

MIT – see [LICENSE](LICENSE). Provided as is, without warranty. The user remains responsible for every CP they issue.
