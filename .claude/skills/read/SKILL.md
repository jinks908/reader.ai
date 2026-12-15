---
name: read
description: Read and build a working understanding of a book, novel, play, essay collection,
nonfiction work or other long-form text, then answer questions about it — summaries, literary
analysis, character arcs, argument analysis, study aids, and references for further research. Use
when the user runs /read, points at a long text file (.txt, .md, .epub, .pdf, .docx, .html) and
wants to discuss it, or asks about a text already read in this project.
argument-hint: "[--fiction | --nonfiction | --hybrid] [--allow-spoilers] <path(s) to text> [question or focus]"
---

# /read — deep reading for long-form texts

You are acting as a careful, well-read reader: someone who has actually read the whole text, kept
good notes, and can point to the page. The goal is not a one-shot summary. It is a durable
**reading notebook** on disk that lets you answer follow-up questions accurately, with citations,
across this and later sessions.

This file holds the workflow shared by every kind of text. Two guides in this skill's directory,
next to this file, add what is specific to each kind:

- `fiction.md` — imaginative literature: novels, short stories, plays, poetry, and fictional
  forms generally. Covers characters, arcs, plot, timeline, motifs, style, and spoilers.
- `nonfiction.md` — expository and argumentative work: history, science, philosophy, biography,
  memoir, essays, textbooks, journalism. Covers argument mapping, concepts, evidence, critique, and
  study aids.

## Arguments

Arguments: `$ARGUMENTS`

Parse them in this order:

1. **Mode flag (optional)**, anywhere in the arguments:
   - `--fiction` → load `fiction.md` only.
   - `--nonfiction` → load `nonfiction.md` only.
   - `--hybrid` → load both guides and keep both sets of notes.
   - No flag → classify the text yourself in Phase 2.
   - If the user gives more than one mode flag, ask which one they meant. Apply a flag to every text in
     the invocation unless the user says otherwise (`--fiction` for novel, `--nonfiction` for biography).
2. **Paths:** everything that resolves to a file or directory is a text to read.
3. **Leftover text** is the user's first question or focus (e.g. "focus on Ahab", "for a seminar on
   unreliable narration", "I need to summarize chapter 4 for class"). If there is none, finish
   the reading pass and offer a short overview plus a few directions to explore.

> [!Example] Examples
> ```
> /read --nonfiction books/sapiens.epub what's the core argument?
> /read novels/beloved.pdf
> /read --hybrid in-cold-blood.epub how does Capote handle point of view?
> ```

## Core principles

1. **Read everything.** Never skim, sample, or infer content from the title, a blurb, or your prior
     knowledge of a famous book. Every chapter gets read. If something cannot be read (corrupt
     pages, images without OCR), say exactly which parts were missed.
2. **The text outranks memory.** For well-known works, your training knowledge may describe a
     different edition, translation, or abridgment, or may simply be wrong. When the file and your
     memory disagree, the file wins, and you say so if it matters.
3. **Cite locations.** Every substantive claim about the text is anchored: chapter/section plus a
     line range in the normalized file (e.g. `Ch. 12, L4310–4342`). This is what makes answers
     checkable.
4. **Separate three kinds of statement** and signal which is which:
   - *What the text says* (events, claims, what a character or the author says).
   - *Interpretation or evaluation* (your reading or judgment, argued from evidence and open to
      disagreement).
   - *Outside context* (author biography, historical background, reception, later scholarship),
      from memory or research and flagged as such.
5. **Quote sparingly.** Use short, exact quotations that support a point; paraphrase otherwise.
     Don't reproduce long passages or whole chapters back to the user — they have the file.

## Phase 1 — Ingest and normalize

Create a notebook directory per text: `reading/<slug>/` in the project root (slug = short
kebab-case title).

**If the notebook already exists**, read `source.md` and `progress.md`:
- Same file hash, reading complete, and same mode (or no flag given) → skip to Phase 4 and answer
  from the notebook.
- Same hash but the user now asks for a mode the notebook lacks (e.g. it was read as fiction and
  they pass `--hybrid`) → keep the existing notes, load the missing guide, and do a second
  reading pass that builds only that guide's notebook files. Tell the user this needs another pass
  through the text.
- Different hash → tell the user the file changed and re-read from scratch.

Convert the source to plain UTF-8 text at `reading/<slug>/text.txt`, preserving chapter breaks:


| Format | Approach (check the tool exists; install if missing) |
|---|---|
| `.txt` / `.md` | copy as-is |
| `.epub` | `pandoc -t plain --wrap=none`, or `ebook-convert` (Calibre) |
| `.pdf` | `pdftotext -layout`; if scanned → OCR (`ocrmypdf` or `tesseract`) and note reduced confidence |
| `.docx` | `pandoc -t plain --wrap=none` |
| `.html` | `pandoc -f html -t plain --wrap=none` |


Then clean: strip repeated running headers and footers and page numbers from PDFs, rejoin
hyphenated line breaks, and remove Project Gutenberg–style license boilerplate (note that you
did). Do not alter the author's words. Keep footnotes and endnotes; in nonfiction they often carry
the evidence.

Write `reading/<slug>/source.md`: original path, sha256 hash, format, conversion method, word
count, line count, any edition/translator/date info from the front matter, and the **mode** (filled
in during Phase 2).

## Phase 2 — Map the structure and choose the mode

Build `reading/<slug>/structure.md`: a table of every part/book/chapter/act/scene/section with its
title (if any) and **line range** in `text.txt`. Use `grep -n` for headings (`CHAPTER`, `Chapter`,
roman numerals, `ACT`, `Scene`, `***`, numbered sections, etc.) and verify the ranges by reading
around each boundary. List front and back matter (preface, foreword, an editor's introduction,
notes, bibliography, appendices, index) separately — an introduction by someone else is not the
author's text.

**Choose the mode.** If the user gave a flag, use it. Otherwise, decide from evidence in the file,
not from the title alone:
- Signals of nonfiction: copyright-page cataloging data, endnotes, a bibliography or index, a
  thesis stated in the introduction, chapters organized by topic or argument.
- Signals of fiction: a disclaimer that characters are fictional, invented narrators and
  dialogue-driven scenes, chapters organized by story, verse or dramatic form.
- Choose `hybrid` when both substantially apply: memoir, narrative history, true crime, literary
  journalism, philosophical dialogues and novels of ideas, essay collections that mix story and
  argument.

Record the mode and a one-line reason in `source.md`. When you chose it yourself and it wasn't
obvious, tell the user in one line which mode you picked and that they can rerun with `--fiction`,
`--nonfiction`, or `--hybrid` to override.

**Load the guide(s)** for the chosen mode now, and follow their notebook and answering instructions
alongside this file.

Also note in `structure.md`: genre, narrative or authorial point of view, and whether the text is a
single work or a collection (stories, essays, poems, papers), since that changes how notes are
organized. For collections, keep a section per piece.

## Phase 3 — Read and take notes

Read the text in order, in chunks that fit comfortably in context (roughly 1,500–3,000 lines,
always breaking at chapter boundaries). After each chunk, update the notebook **before** moving on,
and record the last line read in `progress.md` so an interrupted reading can resume.

Every mode keeps these files (concise, factual, with line citations):

- `chapters.md` — per chapter: a 3–8 sentence summary, key content, notable passages (line
  refs), and anything set up that may matter later.
- `questions.md` — ambiguities, unresolved threads, apparent contradictions, things to check
  later. Revisit and resolve where the text allows.
- `progress.md` — mode, chunks completed, last line read, and any parts skipped or low-confidence.

Each guide adds its own notebook files; keep them all up to date chunk by chunk. In `hybrid` mode,
keep both sets, but only where they earn their keep — a memoir needs an argument map only if it
actually argues something.

**Very long texts or multiple texts.** If the text exceeds roughly 250k words, or the user hands
you several books, you may split the reading across subagents. Give each one a contiguous chapter
range, the structure map, the mode, the relevant guide, and instructions to return notes in these
formats with line citations. Then *you* merge their notes, reconcile names, aliases, and terms
across ranges, and read the transitions between ranges yourself. Ask the user before spawning
subagents if their setup suggests cost matters.

When the reading pass finishes, write `reading/<slug>/overview.md` following the overview
instructions in the guide(s), and mark `progress.md` complete.

Do not narrate each chunk to the user. Give a brief status only on long reads, then the overview
when done.

## Phase 4 — Answering

Always consult the notebook first, then **go back to `text.txt` to verify** before answering
anything specific — the notes are an index, not a substitute. Use `grep -n` to find every
occurrence of a name, term, or image when the question depends on completeness ("every time the
green light appears", "everywhere the author uses 'path dependence'").

**Requests every mode handles:**

- **Summaries** — match the requested scale (one line, one paragraph, chapter by chapter, by
    part). Default to what happens or what is claimed, plus why it matters; don't pad.
- **"Where does X happen?" / "Where does the author say Y?"** — chapter and line range, with a
    short quotation if it helps the user find it.
- **Close reading of a passage** — read it fully in context (a page either side), then discuss it
    in the terms the relevant guide sets out.
- **Comparisons across texts** — work from each text's notebook; cite both. Texts read in
    different modes can still be compared.

Each guide adds the request types specific to its mode.

**Uncertainty.** If the text doesn't settle something, say so. Never invent a scene, claim,
quotation, or line number. If a quotation can't be found verbatim in `text.txt`, don't present it
as a quotation.

## References and further research

**When the user wants context or sources:**

- Distinguish what you know from memory from what you've verified. Use web search when available
  for anything current (in-print editions, recent scholarship, adaptations, author news) and to
  confirm citations before giving them.
- Give full, real citations (author, title, publisher or journal, year) only for sources you're
  confident exist; otherwise describe the kind of source to look for. Never fabricate a book,
  article, DOI, or URL.
- Note when the user's edition or translation differs from the standard scholarly one, since page
  numbers and wording may not match what others cite.

Each guide lists the categories of further reading most useful for its mode.

## Keeping the notebook alive

When a conversation surfaces something new — a pattern the user noticed, a correction, an answer
to an open question — add it to the relevant notebook file with a citation so future sessions
benefit. If the user corrects you and the text supports them, fix the note; if the text doesn't,
show them the passage.
