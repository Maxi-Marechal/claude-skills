---
name: "pmt-question-markscheme-pdf"
description: "Build one PDF from Max's uploaded PMT/past-paper PDFs: each chosen question cropped as a screenshot, followed straight away by its mark scheme screenshot."
---

# Question + mark scheme PDF (Max's Project)

Use when Max asks for "a PDF of today's work", "screenshots of each question and its mark scheme straight after", or similar. Source is PhysicsAndMathsTutor (PMT) papers.

## Step 1: Get the files
- The workspace can't download from PMT (site blocked) and WebFetch only opens URLs Max pastes himself. So list the exact PDFs needed (numbered, with links from his revision plan, QP and MS separately) and ask him to attach them.
- Note which sets have the mark scheme appended at the back of the same PDF (older Set A / Set B) versus separate QP and MS files (Set C, physics Set N, etc.).
- Work out the question list from his plan (e.g. the Daily Plan xlsx: read hyperlinks and question numbers with openpyxl). Keep his order. Note part restrictions (e.g. "do parts a and b") and put them in the page header.

## Step 2: Inspect the PDFs
- `pdfinfo`, `pdftoppm -r 60 -png`, then `montage` thumbnail sheets and Read them to see the layout.
- `pdftotext -layout` per page and regex to find question numbers.
- Use `pdfplumber` extract_words to find question-number positions (`x0` < ~90, text equals the next expected number; ignore matches like `1.2`). `pip install --break-system-packages pymupdf` if fitz is missing.
- Question start = y of the number minus about 5. Question end = start of the next question (or the page bottom, continuing onto the next page).
- Mark scheme boundaries: for tabular PMT physics MS, each question ends at a row with the word "Total" at the left (x0 < 110), so question n runs from the previous Total to this one. For other sets, find the "Q2." or "2." label with `page.search_for`.
- For questions with an awkward end, find the last mark label such as `(5)` with `search_for` and crop at its y1 + 8.

## Step 3: Build with PyMuPDF (fitz)
- Each item is (title, (qp_file, [(page, y0, y1), ...]), (ms_file, [(page, y0, y1), ...])). Segments can span pages.
- Crop each segment as a vector clip with `show_pdf_page(rect, src, pno, clip=clip)`. This keeps it identical to the original and sharp. Do NOT retype or reword.
- Trim whitespace: render the clip greyscale with numpy and find the first and last non-white rows (threshold < 235), then shrink the clip.
- A4 pages (595x842). Header bar 30pt high: blue (0.1,0.25,0.55) "QUESTION", green (0.1,0.45,0.2) "MARK SCHEME". Header text `Title  |  QUESTION` with "(continued)" on overflow pages. Stack segments down the page; if too tall, scale down to fit.
- Order: question n, then its mark scheme, then question n+1. Never put all answers at the back.
- Add PDF bookmarks (`set_toc`) for each question so Max can jump between them.
- Save to /mnt/user-data/outputs/ with a clear name, e.g. `Today_<date>_Questions_and_MarkSchemes.pdf`.

## Step 4: Check before sending
- Render pages at ~40 dpi into contact sheets (`pdftoppm` + PIL) and Read them all. Look for cut-off questions, missing parts, wrong question numbers or MS rows, and blank pages.
- Recheck pages where the cropping was fiddly (multi-page questions, the last question of a paper) and fix the boundaries.
- Count questions against the plan (e.g. 34 questions, 78 pages).

## Step 5: Reply
Send with SendUserFile. Keep the reply short for his phone: total questions and pages, what the blue and green headers mean, the order of topics, parts to skip, and a reminder to cover the green pages until he has answered. If time is tight, say which topics to do first.

## Gotchas seen before
- Question-number detection on physics QPs failed first time because numbers like `1.2` matched. Require x0 > 60 and exclude `\d+\.\d`.
- Some questions on a page continue the previous question's MS table. Check each MS crop.
- Flag content outside syllabus or Year 2 content if it shows up. Max studies Edexcel Maths (9MA0), OCR Physics A (H556) and OCR CS (H446).