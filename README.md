# Versus graded leaderboards dataset, release 2026.12.03 (v1)

**STATUS: PUBLISHED.** Published on 2026-12-06 at https://tryversus.io/dataset/ under the Versus dataset licence (see LICENSE in this bundle): free for anyone to use, including in commercial products and including as training or evaluation data for AI systems, with attribution to Versus. This bundle was built on 2026-12-03 from the graded store snapshot of 2026-12-02; the data is unchanged from that build, only the licence and status lines were applied at publication.

## What this is

A dated snapshot of the Versus graded store: sports leaderboards in which every figure was checked against two independent sources before it was allowed to print, with the sourcing state of every row carried in the data itself. The live version of every board is at tryversus.io; this dataset is a dated snapshot, and every board in it carries its own as of date.

- Snapshot source: files/api-v0/data/store.json (SHA-256 in the VERSION file), the same snapshot the Versus MCP server publishes, plus the graded packets in files/ for the board families that postdate the store snapshot.
- Store data as of: 2026-12-02. Release version: 2026.12.03.
- Contents: 159 boards, 3,419 rows. One CSV per board in boards/, one combined JSON bundle (versus-dataset-v1.json) mirroring the same boards with their full notes, a data dictionary (DATA-DICTIONARY.md), a changelog (CHANGELOG.md), a VERSION file and a SHA-256 manifest (MANIFEST.sha256).

## Scope: closed history only

The rule for the free tier is that closed history ships and live surfaces stay home. In this release:

- Closed calendar year boards: most goals 2016 to 2025 and most assists 2017 to 2025 (men, global cut).
- The Ballon d'Or layer: full final rankings, men 1956 to 2026 and women 2018 to 2026 (80 boards; 2020 was not awarded and ships as a labelled not_awarded row), plus the derived podiums board.
- Closed season boards: top scorers for the completed 2025/26 league seasons (Premier League, La Liga, Serie A, Bundesliga, Ligue 1, Saudi Pro League).
- Rolling calendar year goals boards over closed windows only (2021 to 2025, 2020 to 2025, 2016 to 2025). Rolling totals are floors, and the boards say so: a total sums only the years in which the player made that year's board.
- All time boards from the graded store (league scorers, Champions League scorers, international scorers, World Cup nation boards, titles boards, NBA scorers, women's international scorers, MLS season points records, La Liga manager wins, furthest goals, fantasy points boards).
- Per country boards from the first closed country surge batch: Argentina, Brazil, England, Indonesia, Japan, Mexico and Saudi Arabia (top scorers, top assisters, goal contributions), plus AFC championship titles by club. One board is held back: Argentina all time top assisters, because its packet table prints anonymised row labels in place of player names. It enters a later release once the packet is repaired.

Stays out, named plainly:

- Live surfaces: the 2026 calendar year boards in progress, the 2026/27 season boards in progress, and the Race to 1,000 counter. A copied file of a live counter is a wrong number waiting to be quoted.
- The Ballon d'Or window boards: not part of the free tier defined in the spec, and the closed status of the men's 2025/26 window is contested between its own packets.
- Rolling assists: the board was filed empty because summing it would require ungraded lines; no graded rows exist to ship.
- Held and ungraded fields: anything the store or a packet holds back ships only as its label, never as a guessed value. Held cells are blank in the CSVs with the reason in the note column.
- The paid API reserve: full match level detail, per competition splits at full depth and bulk high volume access are not in this bundle.

## Sourcing labels

Every row carries a sourcing_state, and contested figures carry both figures in the data (a variant column or the note), never merged. The vocabulary is defined in DATA-DICTIONARY.md. Headline counts for this release: 2,853 confirmed rows, 329 mismatch rows, 67 contested rows, 134 cannot_verify rows (the calendar assists family, where no published lineage prints full basis assists on the Opta standard; figures the packets themselves print beside that label are single lineage printings carried for the record), 109 assists cells labelled single_source_labelled in the data under the founder's 2026-12-03 ruling (assists may publish on one credible source, labelled, where no second lineage exists), and one figure held as a published range rather than a picked number (Maysa Jbarah, women's international scorers).

## Corrections

Versus keeps a corrections log: every grading pass, ruling and fix is entered in files/corrections-log.md (1,763 entries at this build). Dataset releases are versioned, never silently overwritten; when a corrections entry touches a shipped board, the next release names it in the changelog.

## Licence and attribution

This dataset is licensed under the Versus dataset licence (see LICENSE in this bundle): free for anyone to use, including in commercial products and including as training or evaluation data for AI systems, on three conditions: name Versus as the source, link to the board page the figure came from, and state the as of date the figure carries. Anyone passing the dataset on must keep the LICENSE file and the per file source lines intact. Figures may not be presented as officially certified or independently audited; the Versus standard is verified against two sources, and the wording must stay that.
