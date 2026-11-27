---
name: working-cp-drafting
description: Draft a working charter party (Word .docx) from a clean fixture recap plus the back-to-back/proforma/last-done CP, keeping the printed form intact with strikes, bold-italic insertions and the base CP's line numbers, plus a one-page review note of points to confirm.
---

# Working CP drafting

Use this skill to produce a **working CP** for a broker's review from a **clean fixture recap** and the **base CP**. The base CP is whatever the recap says the fixture is "otherwise as per": the owners' back-to-back head CP, the charterers' proforma, or the last done CP. The output is a .docx marked "WORKING COPY – NOT FOR SIGNATURE" and a separate one-page review note.

Before drafting, ALWAYS read:
- `references/recap-rules.md` – how to read a recap and apply it to the base CP (29 rules). Apply every rule on every fixture.
- `references/house-conventions.md` – the user's own desk conventions (company names, place-of-CP default, naming). If it is still the blank template, use the defaults stated in it.

## Inputs
1. **Clean recap.** Usually an email body or a .txt/.pdf/.docx attachment. Read every numbered item. The recap always prevails over the base CP.
2. **Base CP.** Usually a PDF or Word attachment, on the recap email or earlier in the same thread. If no base CP can be found, do NOT invent one. Stop and report that the base CP is missing.

## Main body (printed form, e.g. NYPE 1946 lines 1–174, GENCON Part I/II)
- Reproduce the form **exactly as it appears in the base CP**, line by line.
- **Line numbers:** put them where that form puts them. NYPE 1946 has them in the left margin only; other forms differ.
- **Never change, add or renumber lines**, even if the base CP's numbering skips numbers or looks wrong. The working CP follows the base CP exactly.
- **Struck wording is never removed.** Printed wording that does not apply is struck through and retained. Keep every strike from the base CP, and strike any further printed words that do not fit this fixture.
- **Typed insertions** are in bold italics. If an insertion runs past its line, it continues on new unnumbered line(s), and the printed wording stays against its own number.
- Show unfilled blank fields as dotted blanks.
- **Base CP insertions:**
  - Keep the generic ones that still apply (crew/stores, gear, supercargo, arbitration wording, etc.).
  - Replace those specific to the earlier fixture with recap terms: place/date, parties, period/trip, delivery/redelivery, laycan, hire, notices, payment, bunkers, commissions/brokers.

### Base CP supplied as a Word file (.docx / .doc / .rtf): edit in place, never retype
Common for charterers' proformas and "last done" voyage CPs (e.g. GENCON-style Part I boxes + Part II + riders).

1. **Convert old formats first.** For .doc, .rtf or .odt, convert to .docx with LibreOffice (`soffice --headless --convert-to docx`). Allow a few minutes; retry once if it fails. Check that the result opens (e.g. `pandoc -t plain`) and that the `<w:strike/>` count in `word/document.xml` is roughly what the original shows.
2. **Unpack and merge runs.** Unpack the .docx with Python zipfile and merge adjacent runs with identical formatting so phrases can be found.
3. **Edit `word/document.xml` directly:**
   - **Strike:** add `<w:strike/>` to the run's rPr, splitting the run first if needed.
   - **Insert:** add a new run with the same font/size plus `<w:b/><w:i/>`.
   - **Point to confirm:** add `<w:highlight w:val="yellow"/>`.
   - **Never** use tracked changes (`w:ins`/`w:del`).
   - **Leave untouched:** existing strikes, boxes, numbering, headers/footers structure and `w:lnNumType`.
4. **Check before delivering.** Validate the XML, render to PDF and look at every changed page.
5. **Voyage CP:** strike each Part I box entry and insert the recap term in bold italics: place/date, owners, charterers; vessel, position, ready date; load and discharge ports, cargo and quantity; freight and payment, laytime and rates, demurrage/despatch; laycan/cancelling, commissions, arbitration; clauses incorporated. Recap main terms with no matching rider clause become new rider clauses after the base's last clause.

### Base CP supplied as a vector PDF
Use PyMuPDF (`pip install pymupdf`):
- **Typed insertions vs printed text:** spans in a bold-italic font are typed insertions; regular font is printed form text.
- **Strikes:** usually thin drawn rectangles (width ≥ 2pt, height < 1.6pt). A character is struck if such a rectangle crosses 35–80% of its height and spans its x-centre. Width-1 rectangles are usually dotted blank leaders, not strikes.
- **Grouping into lines:** group characters into rows by y. A row starting with a number is a new form line; rows without a number continue the previous line.
- **Clean up:** fix partial-word strike detections and merged words without changing printed wording.
- **Scanned/image PDFs:** OCR, then verify strikes and insertions visually against page images before trusting them.
- **Always render the base CP pages and compare them with your extraction.**

## Rider clauses
- Carry over the base CP rider **word for word**, amending only where the recap requires ("logically amended as per main terms").
- **Replace from the recap:** vessel description and speed/consumption; hire payment terms; Owners' bank details; bunker quantities/prices and settlement; ILOHC and C/V/E lump sums; notice periods; hold cleanliness; on/off-hire survey; any rider clauses the recap deletes or rewrites; the CP chain (head / disponent / performing owners).
- **Disapply** base provisions that cannot fit a trip charter (e.g. first employment ex dry dock) and say so in the clause.
- **BIMCO clauses** the recap adds but whose full text you do not have: incorporate by reference and add a drafting note. Never invent clause wording.
- **Add at the end:** confidentiality (if in the recap), "otherwise as per base CP logically amended", and recap precedence.
- **Never carry the earlier fixture's commercial terms** (its hire/freight, period, bank details, brokers, emission-scheme accounts) into this CP.

## Flagging
- **Yellow highlight plus an entry in the review note** for anything to confirm: recap typos or contradictions; unknown names (place of CP, P&I club); garbled names; back-to-back gaps where the recap is looser than the base CP.
- **Check the base CP PDF for fake redactions.** If black boxes hide text that can still be extracted, warn the user. Do not reproduce the hidden figures.

## Document layout
Two files per fixture:
1. **Working CP** – no cover page and no drafting notes inside it; points to confirm are only yellow-highlighted where they sit.
   - A4. The form first (e.g. Times New Roman 8pt in a borderless table with a line-number column, or the base .docx edited in place).
   - Then "Rider Clauses to M/V … – Charter Party dated …" (e.g. Arial 10pt, underlined bold clause headings).
   - Then signature blocks.
   - Header: "WORKING COPY" + vessel/parties/CP date. Footer: page X of Y.
   - File name: `MV_<VESSEL>_<Charterer>_Working_CP_<DDMonYYYY>.docx`
2. **Review note** – `MV_<VESSEL>_<Charterer>_Review_Note_<DDMonYYYY>.docx`: one A4 page with a "Recap in brief" table, a numbered "Points to confirm / insert in the working CP" list (each item starting with its line or clause number in bold), and "Back-to-back gaps and warnings".

## Verify before delivering
- Convert to PDF and look at the form pages and a sample of rider pages.
- Search the output for leftovers of the earlier fixture: its hire/freight figure, place/date, brokers, bank account, delivery port, vessel name, CP date.
- Run the housekeeping checklist (rule 28 in `references/recap-rules.md`).

## Saving and reporting
- Give the user both .docx files (or save them to the cloud folder named in `house-conventions.md`, uploaded as .docx without converting to Google Docs).
- Report back briefly: one line on what was produced; a numbered list of the highlighted points to confirm; any back-to-back gaps or redaction warnings.

## Optional: running automatically from an operations mailbox
Only when the user has connected their own mail and drive and asked for automation:
1. Search the mailbox for recap emails not yet processed (subject or body containing "clean recap" / "clean fixture recap" / "clean fixed"), excluding threads labelled `CP-Drafted`.
2. For each one, find the base CP attachment in the same thread. If it is missing, skip it and list it as "base CP missing".
3. Draft the working CP and review note as above, finishing each fixture before starting the next.
4. Save both to the drafts folder named in `house-conventions.md`.
5. Label the thread `CP-Drafted` so it is not drafted twice. Do not create email drafts.
6. **Never send anything to counterparties.** Drafts are for internal review only.
