# Data dictionary, Versus dataset release 2026.12.03 (v1)

## File layout

- boards/<board id>.csv: one file per board. The first three lines are comment lines (prefixed #) naming the release, the board, its as of date, its page at tryversus.io and its source file. The CSV header row follows.
- versus-dataset-v1.json: the same boards in structured form, each with title, sport, basis, as of date, board URL, source file, columns, rows and board notes.
- Every row in every file carries: the board's ranking or section position, the athlete, club or nation name as the board carries it, the board's stat columns, a sourcing_state, and a note column that is empty unless the row needs one.

## Column definitions by board family

- Calendar year goals: rank, player, nation_club (nation and club as printed), goals, games, sourcing_state, variant_note (the packet's per line verification text for mismatch and contested lines, carrying both figures).
- Calendar year assists: rank, player, games, assists, sourcing_state, note. A blank games or assists cell with a NOT COVERED note means no lineage prints a full basis figure on the Opta standard. For mismatch and contested rows the note carries the packet's section 2 block with both gradings.
- Ballon d'Or rankings: place, player, nationality, club, points, sourcing_state, note. Points print exactly as the packets publish them; for the men's 2010 to 2015 packets that is vote share percentages. A blank points cell means the governing source publishes no points for that place (men 2026, places 11 to 29; the variant points from the second source are named in the note).
- Ballon d'Or podiums: year, award (men or women), place, player, club, points, sourcing_state, note. One row per podium finish; the 1991 men's second place is a three way tie and prints as three rows.
- Sectioned boards (closed league seasons, per country boards, AFC titles): section (confirmed, mismatch or cannot_verify, the packet's own presentation, preserved rather than merged into a single ranking), section_rank (the row number inside its section), name, then the board's stat columns (games, goals, assists, goal_contributions, titles, club as printed). A stat column followed by a <stat>_variant column means the packet prints two figures for that cell; both ship, never merged. A stat column followed by a <stat>_sourcing column carries a per cell sourcing label.
- Rolling goals: rank, player, nation_club, goals_floor, games_floor, years_boarded (for example 5 of 5), sourcing_state, note. Totals are floors: they sum only the years in which the player made that year's board, so a player's true window total is the printed figure or higher.
- Store boards: rank, name, then the board's own stat columns (goals and games for scorer boards; titles, finals, top_2_finishes, semi_finals, tournament_appearances for the World Cup titles board; wins, draws, losses, matches, tournament_appearances for World Cup wins; tournament_appearances, titles, wins for World Cup appearances; goals, tournament_appearances, matches for World Cup goals; distance and record_basis for furthest goals; fantasy_points, points_per_game and best_season for the fantasy boards), a detail column where the board carries one (nation, club, years or competition text), sourcing_state and note.

## Sourcing state vocabulary

- confirmed: two independent lineages agree on the figure. For store boards, the store's graded line under the two source standard.
- confirmed_chart: confirmed through the published year end chart lineage (the calendar goals label for lines whose research origin is the ESPN year end chart, republished verbatim by multiple independent outlets and corroborated where scopes overlap). The label is printed openly rather than folded into confirmed.
- contested: the lineages, or the producer and checker gradings, disagree and a ruling is pending or the packet carries the cell as contested. Both figures are carried in the variant column or the note.
- mismatch: two lineages print different figures; both are carried, never merged. The printed value is the governing or adopted figure; the other is in the variant column or the note.
- cannot_verify: the cell cannot be carried at the two source standard. In the calendar assists family the packets print single lineage figures beside this label for the record; they are not confirmed figures. Where a packet prints NOT COVERED, the value ships blank and the label ships in the note.
- single_source_labelled: the figure rests on one credible lineage and is labelled as such, under the founder's 2026-12-03 ruling that assists may publish on a single credible source with the label printed where no second lineage exists. In sectioned boards this label appears in a <stat>_sourcing column; it describes that stat cell, not the whole row.
- includes_cannot_verify_line: a rolling total that sums at least one year line its own packet labels cannot verify (a single lineage line). The component is named in the note.
- partial_held_range: the figure is held as a published range of versions, never a single picked number. The versions are listed in the note.
- not_awarded: the award was not given that year (Ballon d'Or 2020, both awards). No standings exist.
- graded: carried in the graded store; the store carries no finer per row state for this board (La Liga manager wins).
- certified_record: the figure is a certified record (furthest goals board, Guinness certified).
- reported: the figure is a reported measurement, not a certified record (furthest goals board).

## Basis vocabulary

Each board's basis line states its counting basis in words: the competitions in scope, the population (club, country, or club and country combined), the era or window, and any definition that decides the count (assists on Opta criteria only; league goals only for league boards; senior or first team matches only unless the basis says otherwise). Two boards with the same title shape but different bases are different boards; never add figures across bases.
