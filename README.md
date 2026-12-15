# reader.ai

`reader.ai` is a Claude Code skill for reading long-form texts closely and building a durable, cited reading notebook. Use it to discuss novels, plays, essays, history, science, and other books without relying on a one-shot summary: it reads the text, maps its structure, keeps notes with line references, and consults the source again when answering follow-up questions.

## Use in Claude Code

This repository already contains the skill at `.claude/skills/read/`. Open the repository in Claude Code and run `/read` with a text file:

```text
/read path/to/book.pdf
/read --fiction path/to/novel.epub
/read --nonfiction path/to/history-book.pdf what is the author's central argument?
/read --hybrid path/to/memoir.docx
```

The mode flags are optional. Without one, the skill classifies the text and selects the relevant guide. Use `--fiction`, `--nonfiction`, or `--hybrid` to choose a mode explicitly. You can also ask a question or give a focus in the same command.

To use the skill in another project, copy the `.claude/skills/read/` directory into that project's `.claude/skills/read/` directory, preserving the files and folder structure. Then open that project in Claude Code and use `/read`.

## What it does

For each text, the skill:

1. Converts supported files to plain text, preserving section breaks, and records the source details.
2. Maps the work's structure and reads it in order, updating notes as it goes.
3. Creates a notebook under `reading/<slug>/` in the project where Claude Code is running.
4. Answers questions from the notebook, checking the original text and citing chapter or section and line ranges.

Shared notebook files include `text.txt`, `source.md`, `structure.md`, `chapters.md`, `questions.md`, `progress.md`, and `overview.md`. Fiction readings add notes such as `characters.md`, `timeline.md`, `themes.md`, and `style.md`; nonfiction readings add `argument.md`, `concepts.md`, `evidence.md`, and other study aids. The exact set depends on the text and mode.

Supported source formats include `.txt`, `.md`, `.epub`, `.pdf`, `.docx`, and `.html`. Conversion tools such as `pandoc`, `pdftotext`, or OCR tools may be needed for some formats; the skill checks which approach is appropriate during ingestion. For scanned PDFs, OCR may reduce confidence, and unreadable portions should be reported.

## Example

The `examples/` directory includes the source PDF for *Jane Eyre* and a completed fiction notebook at `examples/reading/jane-eyre/`. It demonstrates chapter summaries, character and place notes, themes, timeline, reading progress, and line-cited overview. The example notebook is provided as a reference; new readings are written to `reading/<slug>/` in the active project.

## Repository layout

```text
.claude/skills/read/
  SKILL.md       Shared reading workflow
  fiction.md     Fiction-specific notebook and answering guide
  nonfiction.md  Nonfiction-specific notebook and answering guide
examples/
  Jane_Eyre_Charlotte_Bronte.pdf
  reading/jane-eyre/  Completed example notebook
```
