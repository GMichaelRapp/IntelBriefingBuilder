# Changelog

## 2.2.1 — 6 December 2026

- **Fixed:** the Sunday Digest's cover could be split across two pages in the PDF, leaving one of them blank or half drawn. It was printed on a named page, which Paged.js laid out with the ordinary margins, so the drawing overflowed. The cover is now printed on a first page with no margins, as the eBook's cover is, and stays whole on every layout.

## 2.2.0 — 5 December 2026: a cover for the Sunday Digest

- **The Cover tab opens for digests**, with five layouts drawn from the issue itself:
  - **Poster:** a field of color, the nameplate, the lead story's section and status, its headline huge, the other headlines under "Also inside," and the issue number in outline beside them.
  - **Photo:** a photo to every edge, the nameplate over a shade at the top, and the cover line, its label, and three more headlines over a shade at the foot. The text is white; the highlight color marks the labels.
  - **Split:** the nameplate on a block of color, a photo below it (or, with no photo, the issue number cut from the highlight color), and the cover line beneath.
  - **Newsprint:** the front page from 2.1, listing every headline with its status.
  - **Finished artwork:** an image made elsewhere is the whole cover.
- **Colors:** six sets to start from (Signal, Klein, Alarm, Phosphor, Ultraviolet, Newsprint), then any field, text, or highlight color.
- **Text:** any item can be the lead story, or write a cover line and a label of your own. Faces for the nameplate and the cover line, a size for the cover line, and switches for the other headlines and the large issue number.
- Every layout ends in a stripe in the section colors, each as wide as its section's share of the items.
- **Printed as the PDF's first page**, edge to edge on Letter with no footer; a switch leaves it out. The ePUB's cover is the same design at 1600 × 2400, and **Save the cover as an image** gives a JPEG for a post.
- A photo is placed with the same sliders as the eBook cover: across, up and down, zoom, and shade.
- A check notes a photo layout with no photo.

## 2.1.0 — 3 December 2026: Sunday Digest

- **Sunday Digest.** A fourth choice at the top, beside eBook, white paper, and brief: a weekly issue of short items.
  - `# Name` starts a section, printed as a colored plate. Sections take teal, bronze, indigo, rust, olive, and slate in turn; `# Cyber {#4B4FA3}` chooses a color. A section with no items prints as plain text, for a running thread.
  - `## Headline {Status}` starts an item, numbered 01, 02, 03 across the issue, with its status under the headline.
  - Lines starting `What happened:`, `Why it matters:`, and `Watch for:` are the item's three beats. They can sit on lines one after another. The labels can be renamed under Issue.
  - Each item lists its sources at its foot, numbered and in short form; the full citations are on the Sources page, numbered in order of first citation, as in the brief.
  - The front page has the nameplate between rules, the volume, number, and date, "This week," and "In this issue" with every item's status. After the items come a watch list of every "Watch for" line, the Sources page, and a colophon with how items are chosen, the publisher, and the ISSN.
  - Checks: an item with no status, a missing beat, no source cited, leftover [guidance], or more words than the cap set under Issue (150 by default).
  - **New issue** keeps the digest's name, publisher, colophon, and settings, and moves the number on by one.
- **Compile items from a source list.** Under Items, open a list file from the OSINT Citation Generator or WOPR's *Export for OSINT Cites*, tick the sources to run, and choose a section. Each becomes an item: the source's title as the headline, a status from its rating's credibility grade (B2 gives Probable), the three beats with guidance, and the source cited. Sources already in the issue are marked and unticked.
- **Save ePUB** for digests: the front page, one file per section, the watch list, and the sources, with pop-up notes, section colors that survive reading apps, and a cover drawn as a newsprint front page listing the headlines. The issue's name, number, ISSN, sections, and headlines go into the package's details. It passes EPUBCheck 5.2.1 with no errors or warnings.

## 2.0.1 — 25 November 2026

- **About this tool.** The version number beside the name opens a box with a quick start, what’s new in the last three versions, and where the tool comes from. It opens by itself on a first visit and once after each update.
- Published by [Zero History](https://zerohistory.net/), and also served at [zerohistory.net/tools/ebook](https://zerohistory.net/tools/ebook/). The GitHub Pages address keeps working.
- The README opens with a quick start and a screenshot.
- The tests now run on GitHub whenever a change is pushed.

## 2.0 — November 2026: eBook Builder

- **eBooks.** A third choice at the top, beside white paper and brief. A book has a cover, half title, title page, copyright page with the colophon, dedication, epigraph, contents with page numbers, parts and chapters, back matter, notes, and an "About the author" page.
  - `# Title` starts a numbered chapter, `# Title {-}` an unnumbered one, `# Title {part}` a part. `* * *` is a scene break, `!>` a pull quote, `?>` a boxed aside.
  - Page sizes: 6 × 9 in, 5.5 × 8.5 in, A5, and US Letter. Typefaces: EB Garamond with Cormorant Garamond, or IBM Plex. Indented or spaced paragraphs; chapter numbers in words, figures, or roman; small capitals to open a chapter; chapters on right-hand pages if wanted.
  - Running heads: the book's short title on left-hand pages, the chapter's title on right-hand pages. None on front matter, part pages, chapter openings, or blank pages.
  - Notes are numbered afresh in each chapter, and each chapter cites a source in full the first time. In the PDF, notes go at the foot of the page or at the back of the book.
- **Save ePUB.** An EPUB 3 package that passes EPUBCheck 5.2: a cover image, one file per chapter with pop-up notes, nested contents, landmarks, embedded fonts, charts as SVG, images as files, and full metadata (ISBN or a kept ID, series, description, subjects, accessibility).
- **Cover designer.** Five layouts (photo to every edge, photo above a band, framed photo, type only, finished artwork), with the image moved and zoomed by sliders, the fade's darkness, title face and size, capitals, position, alignment, colors, a line above the title, and which details show. The title is fitted and its lines balanced. **Save the cover as an image** gives a JPEG.
- **Edit sources here.** Every source has an Edit button with the OSINT Citation Generator's fields, a live preview of the full and short notes, and the generator's checks. **New OSINT source** adds one from scratch. **Save these sources as an OSINT list file** sends edits back to the generator. This works in white papers and briefs too.
- The PDF is named after the title when you save it.
- The project is kept in the browser under its own name, apart from the White Paper and Intel Briefing builders.
- Fixed: the "An organization" box for an author now reads the same for every kind of publication.

## 1.3 — October 2026

- **Several authors.** Under Paper, each author now has a name and a biography of their own, in an order you set with the arrows.
  - The cover lists them all ("Jane Doe, John Roe, and Ann Lee"), keeping each name on one line.
  - "Cite as" follows Chicago bibliography form: only the first name is inverted, and more than six authors give the first three and "et al."
  - Tick "An organization" to keep a name such as RAND Corporation as written.
  - The "About this paper" page gives each author's biography in turn.
- The author biography has moved from Back page to Paper, beside the author's name. Projects saved before 1.3 open with their author and biography in the new list.
- Fixed: a source cited only in a biography was reported as not cited.

## 1.2 — October 2026

- **Source numbers in the brief's text.** A citation, `[@key]`, now prints the source's number, raised and in gold, where it stands. The number matches the source's entry on the Sources page and links to it in the PDF. A source keeps its number each time it is cited; `[@one; @two]` prints both numbers.
- In a brief, footnotes are marked \*, †, ‡, §, ‖, ¶ (then doubled), so they are not confused with source numbers.
- The numbers can be turned off under Brief. The brief then prints as in 1.1: citations print nothing in the text, and notes are numbered.
- Web addresses in citations are now links in the PDF, both in white paper footnotes and on the brief's Sources page.

## 1.1 — October 2026

- **Intelligence briefs.** A switch at the top now chooses between a white paper and an intelligence brief. The brief has its own design:
  - a full-bleed cover photo with the brief's name, number, and date
  - an "In this brief" page with the colophon
  - numbered stories that run on, each with a "So, why does this matter?" box (`?>`)
  - a Sources page, numbered in order of first citation
- In a brief, `[@key]` prints nothing in the text and adds the source to the Sources page. `[ORIGINAL STORY: @key]` labels the entry.
- Citations can now start with a label or a lead-in word: `[ORIGINAL STORY: @key]`, `[see @key]`. In a white paper, the lead-in prints in the footnote.
- `?>` boxes also work in white papers.
- Chart labels now use the built-in Plex fonts. Before, they asked for a font name the page does not define and fell back to the browser's default.
- Source keys skip a leading "The" in an organization's name and drop apostrophes, so The Economist Staff on "Russia's grey zone" becomes `economist-russias`.
- EB Garamond and Cormorant Garamond are built into the page for the brief: Latin, Latin Extended, and Cyrillic.

## 1.0 — October 2026

First release.

- A white paper built from what you type, as US Letter pages, saved as a PDF through the browser's print dialog. The paper has these parts:
  - a cover with masthead, paper number, title, author, version, page count, and an optional cover image
  - a contents page with page numbers, a list of figures and tables, and an "About the series" box
  - a one-page executive summary with numbered key findings and recommendations
  - numbered sections and subsections, each section starting a new page
  - footnotes at the foot of each page, numbered through the whole paper
  - appendices lettered A, B, C, with the Admiralty source rating key available as a table
  - an "About this paper" page with the author, a "Cite as" line, version history, and the series list
- Running headers with the paper number and section, and footers with the short title and page number.
- Citations from OSINT Citation Generator list files: [@key, p. 45] gives the full footnote the first time and the short form after that.
- Column, bar, and line charts drawn from pasted data, plus tables, timelines, key numbers, and images, all numbered and captioned with their sources.
- Key points, margin notes, labeled rows for recommendations and indicators, block quotes, and lists.
- Checks for missing titles, unknown source keys, figures without sources, unplaced visuals, and uncited sources.
- Projects save to a file and reopen on any computer. Work in progress is kept in the browser.
- Runs entirely in the browser, and nothing is sent anywhere. Fonts are built in, so the PDF looks the same on every computer.
