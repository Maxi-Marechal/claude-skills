---
name: "max-revision-plan"
description: "Build Max's tick-off Excel revision plan for any of his subjects (Maths, Physics, Computer Science, French) in the exact Daily Plan layout. Picks the subject itself."
---

# Revision plan for any subject

Use whenever Maximilien asks for a revision plan, tick-off list or "the spreadsheet like last time" for a test, quiz or assessment. Address him as Maximilien. Look back through this Project for earlier plans if he refers to "the last one".

## Step 1: work out the subject yourself (never make him choose)
Infer it from what he names: chapters or sub-topics like 5.1, 7.3 and words like circles, factor theorem, binomial = Maths; circuits, SUVAT, units, uncertainty = Physics; processors, OOP, pseudocode, spec refs like 1.1.1 = Computer Science; vocab, tenses, themes, futur proche = French. Use the spec PDFs in the Project to confirm. If one request covers several subjects, make one workbook per subject. Only ask a single short question if the subject is truly unclear.

## Step 2: gather the content (rules for every subject)
- NEVER invent question numbers or links. Web-search each resource first (WebFetch only accepts URLs that came from a search result), then WebFetch the PDF with the prompt "list every question number with a one-line description and marks, and flag content outside the spec or not yet taught". Keep only questions matching the named topics. Report any link that could not be opened in the footer note and in the reply.
- Schedule from the day after today to test day: skim notes, topic sets (easy to hard), a timed no-notes mock, redo-cold on every lost mark, a light test-day skim. About 4-7 tasks a day, heavier early. If he has not given the test date, assume one, say so, and put it in the yellow cell.
- He prefers strict exam conditions, no hints, full working, and immediate re-testing after an error. Put a subject-specific "watch out for" tip in the Notes column of each task.

## Subject rules
**Maths (Edexcel 9MA0).** Source: PMT Edexcel topic questions. URL pattern `https://pmt.physicsandmathstutor.com/download/Maths/A-level/Pure/[Topic-Folder]/Edexcel-Set-[A|B|C]/[QP|MS|MA]/[Name].pdf`; Set A/B older questions with mark scheme at the back; Set C is 2021-24 with separate QP and MS; cheat sheets under `Cheat-Sheets-Edexcel` or `Cheat-Sheets`. Skip calculus, radians, logs and Year 2 content until taught. Tips: formal wording (Factor Theorem statement), missing negative roots, systematic root-finding not guessing, sign slips, integer form ax+by+c=0, radius vs diameter, brackets in expansions. Include Maths Clinic (Tue and Thu after school) as a task when relevant.
**Physics (OCR H556).** Source: PMT OCR A-level Physics topic questions, Isaac Physics problem sets, OCR past papers; verify URLs by search. Tips: prefix conversion direction (mm to micro-m to nm), rounding to stated significant figures, factor-of-10 slips, sanity-check magnitudes, unit labels, SUVAT equation choice with clear working, uncertainty by range divided by 2 (not standard deviation).
**Computer Science (OCR H446).** Source: PMT OCR CS topic questions, `https://pmt.physicsandmathstutor.com/download/Computer-Science/A-level/Topic-Qs/OCR/[spec-section]/Set-[A|B]/[topic-number].%20[Topic%20Name]%20QP.pdf` (MS files for Set B; Set A often has none, so link the PMT topic page and say so). If he shares a question-level analysis, map lost questions to the closest PMT ones. Do not invent a teacher-set retest. Add spaced redo-cold checks about one and two weeks out. Mark hand-written pseudocode to OCR H446 conventions, not Python, and ignore capitalisation or quote style.
**French (AQA 7652).** No PMT. Tasks are concrete drills, not question numbers (for example "10 sentences EN to FR using futur proche", "re-quiz the 12 missed words"). Link only verified resources (AQA past papers, Hugo Decrypte, his own quiz lists). Tips: futur proche vs futur simple, accents, false friends, noun/verb pairs, articles and gender; he is native in spoken French so target written accuracy. He submits by photo, so use "Send Claude a photo to mark" rows.

## Step 3: output. One workbook, one sheet "Daily Plan" (match exactly)
Build with openpyxl (load the xlsx skill first). Arial 14 throughout (title 16 bold navy 1F3864).
- Row 1: title formula showing the test date: `="<Subject> Assessment Revision Plan: <topics> ("&TEXT($B$4,"ddd d mmm yyyy")&")"`.
- Row 2 (italic): "How to use: set the Done column to a tick when finished (tap the cell and pick from the list). Notes column is for you. Rows turn green and strike through when ticked."
- Row 3 Progress: A3 "Progress", B3 `=COUNTIF(F6:F<last>,"✔")`, C3 "of", D3 `=COUNTA(D6:D<last>)`, E3 `=IFERROR(B3/D3,0)` as 0%. Bold, centred.
- Row 4: A4 "Test date", B4 a real date in blue bold on yellow fill FFFF99, format d mmm yyyy. The only input. C4 italic note: date assumed if not given; change it and every date moves.
- Row 5 header (navy fill, white bold, centred, wrapped, height 40): Day | Date | Spec topic | Task | Resource (tap to open) | Done | Notes.
- Rows 6+: one row per task. Widths A9 B15 C24 D72 E34 F10 G52; hidden column H holds days-to-go (integer). A `=TEXT($B$4-H6,"ddd")`, B `=TEXT($B$4-H6,"d mmm")`. Never hardcode dates. C is "x.y Topic name" (or "All" for mixed tasks). D is task plus exact questions. E is a hyperlink (blue underline) or blank. F defaults ☐ (20pt bold centred) with list validation "☐,✔". G is a prefilled tip he can overwrite.
- If a task has a separate mark scheme file, add a following row "Mark it against the mark scheme and note every lost mark" with that link, same date and topic. If the scheme is at the back of the PDF or missing, say so in Notes.
- Style: bands alternate F2F2F2/FFFFFF by day, thin BFBFBF borders, wrapped text, row heights from text length, freeze panes A6. Conditional formatting on A:G with `=$F6="✔"`: fill C6EFCE, strikethrough, font 375623.
- Three blank rows below the plan, then "Score by topic" (bold 16 navy) with header Topic | Name | Done | Score in C:F. One row per topic: C ref, D name, E `=COUNTIFS(Crange,C&"*",Frange,"✔")&" of "&COUNTIF(Crange,C&"*")`, F the same ratio with IFERROR as 0%. Final row "All" shows overall (B3 of D3, E3). Colour scale on F (F8CBAD at 0, FFE699 at 0.5, A9D08E at 1). Mixed tasks count towards overall only.
- Grey italic 11pt source footer. No other sheets (no Dashboard, Topic Tracker or Exam Checks unless he asks).

## Step 4: verify and deliver
Run the xlsx skill's recalc.py (zero errors). Copy the file, tick a few rows with openpyxl, recalc, and check Progress and the by-topic counts against a manual count. Deliver with SendUserFile. Reply: one short summary, the subject you chose, the assumed test date, and any unverified links.