# Book TOC proofreading · proofread-book-toc

[中文](README.md)

A Codex skill for editors checking a typeset book. Give it a PDF containing both the table of contents (TOC) and the body. It checks titles, hierarchy and opening page numbers, and catches headings missing from the TOC by starting with the body.

## Use it in Codex

The [standalone skill package](packages/proofread-book-toc.zip) contains the instructions, interface metadata and license.

Open this repository as a project in Codex and invoke `$proofread-book-toc`. To use the skill in another project, copy the entire [proofread-book-toc directory](.agents/skills/proofread-book-toc/) into that project's `.agents/skills/` folder, then open the project in Codex.

Place the proof PDF in the project or attach it if your interface supports uploads. To try the included [sample proof](examples/sample-proof.pdf), send this prompt.

> Use $proofread-book-toc to check the table of contents in examples/sample-proof.pdf against the body. List anything that needs correction or editorial review.

Compare the report with the [expected findings](examples/expected.md). For your own book, replace the filename in the prompt.

## What it checks

- **Coverage and hierarchy.** The skill identifies structural headings in the body and checks which levels the book's TOC includes. It then checks entries in both directions to find omissions, extra entries, misplaced titles and changes of level.
- **Printed page numbers.** On a two-page spread, it locates the heading on the left or right page. It tracks separate numbering sequences, such as Roman numerals in the front matter followed by a restart at page 1. Unreadable headings or folios are flagged with their location.
- **Wording.** Line wrapping, alignment spaces and dot leaders can be disregarded. Wording, numbering, subtitles, punctuation and meaningful spaces are checked against the printed heading.

The report leads with findings and gives the TOC wording, what appears in the body, and a location the editor can revisit. The host needs to render PDF pages and show page details at a readable scale. OCR can help locate text in scans. The rendered page provides the evidence for resolving a discrepancy.

## License

The skill, documentation and original sample content are released under the [MIT license](LICENSE). The SimSun and SimHei font subsets embedded in the sample PDF retain their respective font licenses. [Font embedding guidance](https://learn.microsoft.com/en-us/typography/fonts/font-faq)
