# Setup guide

## 1. What you need
- A Claude account (claude.ai or the Claude desktop app). A paid plan is recommended for regular use: a long CP with riders takes a fair amount of work per fixture.
- **Code execution and file creation** switched on (Settings → Capabilities). Skills need it to build Word files. On Team/Enterprise plans an owner enables it under Organization settings.

## 2. Tailor the skill to your desk (5 minutes)
Open `working-cp-drafting/references/house-conventions.md` and fill in:
- your own company names, so Claude never flags them as unknown parties;
- your default place of CP when the recap is silent;
- party renamings or local form changes a reader might mistake for typos;
- the drafts folder name, if you will automate.

You can skip this step. The defaults in the file are sensible.

## 3. Upload the skill
1. Zip the **folder** `working-cp-drafting` itself, not the files inside it. The zip must contain `working-cp-drafting/SKILL.md`. (The ready-made `working-cp-drafting-skill.zip` on the Releases page is already in this shape.)
2. In Claude, go to **Customize → Skills**, click **+ → Create skill → Upload a skill**, and choose the zip.
3. Make sure the skill is toggled on.

On a Team or Enterprise plan, an owner can provision the skill for the whole desk so that nobody has to upload it individually.

## 4. Draft a CP (manual use)
Start a new chat and attach:
- the **clean recap** (paste the email text, or attach the .txt/.pdf/.eml), and
- the **base CP** (PDF or Word: the back-to-back, proforma or last done CP).

Then ask: *"Draft the working CP from this recap."*

You get back:
- `MV_<VESSEL>_<Charterer>_Working_CP_<date>.docx`: the working CP;
- `MV_<VESSEL>_<Charterer>_Review_Note_<date>.docx`: recap in brief, numbered points to confirm, back-to-back gaps.

Work through the review note, check the yellow-highlighted spots in the CP, and correct anything in Word as usual.

**Tip:** if a draft gets something wrong, tell Claude what the right reading was and why. Then add that lesson as a new general rule in `recap-rules.md` and re-upload the skill. This is how the 29 rules were built.

## 5. Optional: automatic drafting from an ops mailbox
If clean recaps arrive at a dedicated mailbox (e.g. `ops@yourfirm.com`), Claude can draft them on a schedule.

1. Connect your own **Gmail** and **Google Drive** to Claude (Settings → Connectors). Each user connects their own accounts, and nothing is shared through this skill.
2. Create a Drive folder for drafts, e.g. **Working CPs**.
3. Ask Claude to set up a **scheduled task** (e.g. nightly), with a prompt like:

   > Using the working-cp-drafting skill: search my Gmail for clean fixture recaps (subject or body containing "clean recap", "clean fixture recap" or "clean fixed") not labelled CP-Drafted. For each, find the base CP attachment in the same thread; if none, list it as "base CP missing". Draft the working CP and review note, save both as .docx to the Drive folder "Working CPs", and label the thread CP-Drafted. Never send any email or create drafts to counterparties. Report the points to confirm for each fixture.

4. Run it once by hand and check the output before you rely on the schedule.

Search for all the subject variants your desk actually uses. "CLEAN FIXTURE RECAP" is easy to miss if you search only for "clean recap".

## 6. Limits to know
- **The output is a draft for review.** Always check it against the recap before it goes to the parties.
- Scanned (image) base CPs work less reliably than vector PDFs or Word files. Strikes are read from the page image, so check them carefully.
- If the recap incorporates a BIMCO clause whose text Claude doesn't have, it incorporates the clause by reference and flags it. It does not invent the wording.
- Claude flags recap contradictions and anything the recap is silent on; it does not guess. Expect a few points to confirm on every fixture.
