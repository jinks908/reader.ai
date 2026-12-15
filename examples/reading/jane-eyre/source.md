# Source — Jane Eyre

- **Original path:** `../../Jane_Eyre_Charlotte_Bronte.pdf` (project root: `jane_eyre/`)
- **sha256:** `06368ff8abb3a89395ce9dfb767c3e8e07c080e3adcd3cf4cde305e1eb38a782`
- **Format:** PDF, 691 pages, text layer (not scanned). Producer: Adobe InDesign CS2 / PDF Library 7.0, created 2008-02-06.
- **Edition:** Planet eBook free edition. Text includes Currer Bell's Preface to the 2nd edition (dated 21 Dec 1847) and Note to the 3rd edition (13 Apr 1848). No editor, introduction, or notes. Chapters numbered I–XXXVIII (XXXVIII headed "Conclusion").
- **Conversion:** `pdftotext -layout` → custom cleaner (`clean.py`, scratch):
  - removed running headers/footers ("Jane Eyre", "Free eBooks at Planet eBook.com"), page numbers, form feeds, and Planet eBook download blurb on title page;
  - rejoined drop-cap initials (e.g. "T   here" → "There");
  - rejoined lines into **one paragraph per line**; verse/song lines stay one per line;
  - rejoined end-of-line hyphenation (kept the hyphen only where the hyphenated form occurs elsewhere and the closed form doesn't, e.g. *drawing-room*, *to-day*);
  - normalized headings to `## Chapter N`.
  - Author's words not altered. Source typos left as-is (e.g. Ch. XXXVIII "my eves" for "eyes"; final sentence ends "pledge of this’").
- **Line numbering:** because each line is a paragraph, a line citation (e.g. `L1234`) points to a paragraph.
- **Word count:** ~185,500 (text.txt). **Line count:** 4,214.
- **Mode:** fiction — user passed `--fiction`; the text is a first-person novel (fictional autobiography).
