# Bluebin — Design (QFD): the Defect list

This document designs one tool of Bluebin, the Defect list, used Standalone by one Team with no Line and no platform. It covers recording a Defect, the Defect Board, Countermeasures, Recurrences and the Defect Sheet. It does not cover the platform, sign-in, the Line, or the Skill Matrix. Terms are defined in [CONTEXT.md](CONTEXT.md); who sees and decides what is in [POWERMAP.md](POWERMAP.md); the practice it serves is Sadao Nomura's Dantotsu.

The cascade was run without the user answering each step. Every weight, target and choice below is a recommendation to challenge, not a decision the user took.

Strength weights used in matrices: **9** strong, **3** medium, **1** weak, blank none.

---

## 1. Goals — the WHATs

| ID | Goal | Weight | Source |
|----|------|:------:|--------|
| G1 | Whoever finds a Defect records it at once, in about a minute | 10 | [CONTEXT.md](CONTEXT.md), Defects: "records a Defect in one line"; Nomura: three to five minutes by hand |
| G2 | The Team sees at a glance where its Defects are found, and feels it must act now | 9 | CONTEXT.md, Defect Board; Nomura ch. 2, visualisation |
| G3 | Nobody is blamed: a Defect is about the work and the Team, never a person | 9 | [ADR-0003](docs/adr/0003-figures-stop-at-the-team-machines-are-measured.md) |
| G4 | The Team sees whether it finds its Defects earlier over time, from D toward A | 8 | CONTEXT.md, second fact of learning |
| G5 | A Defect gets its Countermeasure fast, and the Team sees whether one like it came back | 8 | CONTEXT.md, Recurrence; Nomura ch. 3, "speed is the key" |
| G6 | A Team starts alone on a Monday, with nothing to set up | 8 | CONTEXT.md, Standalone |
| G7 | What one Team learned reaches the people who could make the same Defect | 6 | CONTEXT.md, Defect Sheet; fourth fact of learning |

Left out on purpose: counting fewer Defects. The aim is to find them earlier, and a Team rewarded for a lower count stops recording.

## 2. Functions — the HOWs

| ID | Function | Dir | Target (now) | Target (future) |
|----|----------|:---:|--------------|-----------------|
| | **Recording** | | | |
| F1 | Record a Defect in one line | ↓ | ≤ 60 s from opening the tool to saved, on a phone | ≤ 30 s |
| F2 | Start with no setup | ↓ | 0 accounts; first Defect recorded ≤ 2 min after landing | same |
| F3 | Keep people out of the record | → | 0 fields that name or identify a person | same |
| | **Seeing** | | | |
| F4 | Show where Defects are found, at a glance | ↓ | the answer read in ≤ 5 s, on one screen with no scroll, legible at 3 m | same, up to 50 waiting Defects |
| F5 | Show how long each Defect has waited for a Countermeasure | ↑ | 100 % of waiting Defects show their age; over 1 working day is marked | age in working time of the Team's Working Calendar |
| F6 | Show the movement between Defect Categories over time | ↑ | last 12 weeks | last 52 weeks |
| | **Answering** | | | |
| F7 | Attach a Countermeasure in one line | ↓ | ≤ 30 s | same |
| F8 | Link a Defect to an earlier one like it | ↓ | ≤ 10 s; a Recurrence is marked on both | the tool proposes candidates |
| F9 | Offer the Defect Sheet | ↓ | five lines, written in ≤ 10 min | same |
| | **Carrying** | | | |
| F10 | Pass a Defect Sheet to people outside the board | ↓ | 1 action gives a read-only link to that Sheet alone | passed to another Line on the platform |
| F11 | Hand over every fact for a Commitment | → | 100 % of facts in one export file | imported by the platform |

## 3. Competitive assessment

**Goal ratings** — 0 to 5 per goal. These are judgments made in this session, not measurements.

| Goal | Us (target) | Paper board, as in Dantotsu | Issue tracker with a "bug" label | Post-mortem document |
|------|:-----------:|:---------------------------:|:--------------------------------:|:--------------------:|
| G1 record at once | 5 | 3 | 2 | 0 |
| G2 seen at a glance, urgency | 4 | 5 | 1 | 0 |
| G3 nobody blamed | 5 | 4 | 2 | 3 |
| G4 earlier over time | 4 | 3 | 1 | 0 |
| G5 fast Countermeasure, Recurrence seen | 4 | 3 | 2 | 2 |
| G6 start alone on Monday | 5 | 5 | 3 | 4 |
| G7 learning reaches others | 4 | 2 | 2 | 3 |

**Function benchmarks** — measured values only.

| Function | Us (target) | Paper board | Issue tracker | Post-mortem |
|----------|-------------|-------------|---------------|-------------|
| F1 | ≤ 60 s | 3 to 5 min by hand (Nomura, from the user's reading notes) | | |

**What this tells us:** the paper board is the alternative to beat, and it wins on G2: a board on the wall of the place where the work is done creates urgency that a screen does not. The tool must not try to beat it there. It earns its place where paper is weak: keeping the history (G4), seeing a Recurrence months later (G5), and reaching people who never pass that wall (G7). A Team that sits together and keeps a paper board loses little by not using this tool, and the design should say so. An issue tracker fails mostly on G3 and G2: it has an assignee and a reporter on every item, and it hides Defects in a list among other work.

## 4. Cascade — Goals → Functions → How → Components

- **G1** Whoever finds a Defect records it at once  _W:10_
  - **F1** Record a Defect in one line  _Dir↓ Target ≤ 60 s_
    - **How**: one text line and one choice of who found it; everything else is optional and comes later
      - **Component**: C2 Record form
      - **Component**: C3 Fact log
    - **How**: a form with the Defect Sheet's five lines at recording — rejected, see T5
  - **F3** Keep people out of the record  _Dir→ Target 0 person fields_
    - **How**: the record has no author, no assignee and no "who made it"; the finder chooses a kind of finder, not a name
      - **Component**: C2 Record form
      - **Component**: C3 Fact log
    - **How**: record the author and hide it in the views — rejected, see T4
- **G2** The Team sees at a glance where its Defects are found  _W:9_
  - **F4** Show where Defects are found, at a glance  _Dir↓ Target ≤ 5 s_
    - **How**: one screen with four columns, A to D, each holding the Defects that wait, made to stay open on a wall screen
      - **Component**: C4 Defect Board
    - **How**: a list with filters — rejected, see T6
  - **F5** Show how long each Defect has waited  _Dir↑ Target 100 %_
    - **How**: each waiting Defect carries its age; over one working day it is marked
      - **Component**: C4 Defect Board
- **G3** Nobody is blamed  _W:9_
  - **F3** (above)
  - **F9** Offer the Defect Sheet (below): its lines name Teams and steps
- **G4** The Team sees whether it finds Defects earlier  _W:8_
  - **F6** Show the movement between Defect Categories over time  _Dir↑ Target 12 weeks_
    - **How**: the share of each Category per week, as shares and not as counts
      - **Component**: C5 Category trend
    - **How**: a count of Defects per week — rejected, see T7
- **G5** A Defect gets its Countermeasure fast, and a Recurrence is seen  _W:8_
  - **F7** Attach a Countermeasure in one line  _Dir↓ Target ≤ 30 s_
    - **How**: one dated line on the Defect; the Defect then leaves the waiting part of the board
      - **Component**: C6 Countermeasure line
  - **F8** Link a Defect to an earlier one like it  _Dir↓ Target ≤ 10 s_
    - **How**: a person links two Defects by hand; the tool marks a Recurrence when the earlier one had a Countermeasure
      - **Component**: C7 Recurrence link
    - **How**: automatic matching of similar text — deferred, see Tensions
- **G6** A Team starts alone on a Monday  _W:8_
  - **F2** Start with no setup  _Dir↓ Target 0 accounts_
    - **How**: a Defect Board is created in one action and reached by a link only its Team has
      - **Component**: C1 Board link
    - **How**: accounts and sign-in — rejected for Standalone, see T1
  - **F11** Hand over every fact for a Commitment  _Dir→ Target 100 %_
    - **How**: the store is a log of dated facts, exported whole
      - **Component**: C3 Fact log
      - **Component**: C9 Export
- **G7** What one Team learned reaches others  _W:6_
  - **F9** Offer the Defect Sheet  _Dir↓ Target ≤ 10 min_
    - **How**: five lines, opened from a Defect, expected for Category C and D
      - **Component**: C8 Defect Sheet
  - **F10** Pass a Defect Sheet outside the board  _Dir↓ Target 1 action_
    - **How**: a read-only link to that one Sheet
      - **Component**: C8 Defect Sheet

## 5. House — Goals × Functions

|          | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10 | F11 |
|----------|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| G1 (10)  | 9 | 3 | 3 |   |   |   | 1 |   |   |   |   |
| G2 (9)   | 3 |   |   | 9 | 3 | 3 |   |   |   |   |   |
| G3 (9)   |   |   | 9 |   |   |   |   |   | 3 |   |   |
| G4 (8)   | 3 |   |   | 3 |   | 9 |   | 1 |   |   |   |
| G5 (8)   |   |   |   |   | 9 |   | 9 | 9 | 3 |   |   |
| G6 (8)   | 3 | 9 |   |   |   |   |   |   |   |   | 3 |
| G7 (6)   |   |   |   |   |   |   |   | 3 | 9 | 9 | 3 |
| **Σ**    | 165 | 102 | 111 | 105 | 99 | 99 | 82 | 98 | 105 | 54 | 42 |
| **Rank** | 1 | 5 | 2 | 3 | 6 | 7 | 9 | 8 | 3 | 10 | 11 |

**Top engineering priorities (from importance):** recording in one line (F1) stands well above the rest, because four goals depend on a Defect being recorded at all. Keeping people out of the record (F3) comes second: it is the only function that serves G3 strongly, and it is also what makes people willing to record. The board (F4) and the Defect Sheet (F9) tie for third. Passing a Sheet outside (F10) and the export (F11) are last, which fits a Standalone tool with one Team; both would rank higher on the platform.

## 6. Roof — Function × Function tradeoffs

Symbols: `◎` strong reinforcement, `○` mild reinforcement, `×` mild conflict, `⊗` strong conflict.

|         | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10 | F11 |
|---------|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **F1**  | — | ○ | ○ | × |   | × |   | × | ⊗ |   |   |
| **F2**  |   | — | ○ |   |   |   |   |   |   | × | × |
| **F3**  |   |   | — | ⊗ | × |   |   |   | ○ |   |   |
| **F4**  |   |   |   | — | ◎ | ○ |   |   |   |   |   |
| **F5**  |   |   |   |   | — |   | ◎ |   |   |   |   |
| **F6**  |   |   |   |   |   | — |   | ○ |   |   |   |
| **F7**  |   |   |   |   |   |   | — | ○ |   |   |   |
| **F8**  |   |   |   |   |   |   |   | — | ○ |   |   |
| **F9**  |   |   |   |   |   |   |   |   | — | ◎ |   |
| **F10** |   |   |   |   |   |   |   |   |   | — |   |
| **F11** |   |   |   |   |   |   |   |   |   |   | — |

**Conflicts that actually shape the design:**

- **F1 ⊗ F9, recording fast against writing the Sheet.** Asking for the five lines when a Defect is recorded is what a 25-minute incident form does. The Sheet is never part of recording: it is opened later, from the Defect, by the Team that made it (T5).
- **F3 ⊗ F4, no blame against urgency.** A board that says "act now" is one step from a board that says "look who did this". The board groups by Category and, when given, by Job. It never shows who found or who made a Defect, because the record does not hold it (T4). In a Team of one this protection is thin; see Tensions.
- **F1 × F4 and F1 × F6, few fields against something to show.** The board and the trend need a Category for every Defect. The Category is derived from one choice the finder always knows, who found it, so no field is added for it (T2).
- **F1 × F8, recording fast against linking.** Looking for an earlier Defect like this one slows recording. Linking is done afterwards, from the board.
- **F3 × F5, no blame against showing age.** A Defect marked as waiting too long puts pressure on someone. The age belongs to the Defect and the Team; the mark is the same for all and names nobody.
- **F2 × F10 and F2 × F11, no accounts against control.** With no accounts, a link is the only key: anyone who gets it reads and records. A Sheet link gives one Sheet and nothing else. At a Commitment, facts recorded with no author cannot be matched to accounts, which is intended (T1).

## 7. Components & Function → Component map

| ID | Component | ADR |
|----|-----------|-----|
| C1 | Board link: a Defect Board created in one action, reached by a link that cannot be guessed | [ADR-0004](docs/adr/0004-a-standalone-defect-board-is-reached-by-a-link-with-no-sign-in.md) |
| C2 | Record form: one line for what was found, one choice of who found it, an optional Job; no other field | ADR-0003 |
| C3 | Fact log: an append-only store of dated facts (Defect recorded, Countermeasure attached, Defects linked, Sheet written); every view is computed from it | |
| C4 | Defect Board: one screen, four columns A to D, the Defects that wait with their age, a wall mode | |
| C5 | Category trend: the share of each Category per week | |
| C6 | Countermeasure line: one dated line on a Defect | |
| C7 | Recurrence link: a link from a Defect to an earlier one, and the mark it produces | |
| C8 | Defect Sheet: the five lines, and a read-only link to one Sheet | |
| C9 | Export: the whole Fact log in one file | |

Suggested build, not yet decided with the user: a Vue single-page app with a Gleam backend and SQLite, the stack the other Bluebin tools use, at an address under `bluebin.app`.

|          | C1 | C2 | C3 | C4 | C5 | C6 | C7 | C8 | C9 |
|----------|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| F1       | 1 | 9 | 3 |   |   |   |   |   |   |
| F2       | 9 | 3 |   |   |   |   |   |   |   |
| F3       |   | 9 | 9 | 3 |   |   |   | 3 |   |
| F4       |   |   | 3 | 9 |   |   |   |   |   |
| F5       |   |   | 3 | 9 |   | 3 |   |   |   |
| F6       |   |   | 3 |   | 9 |   |   |   |   |
| F7       |   |   |   | 3 |   | 9 |   |   |   |
| F8       |   |   | 3 |   | 1 |   | 9 |   |   |
| F9       |   |   |   |   |   |   |   | 9 |   |
| F10      | 3 |   |   |   |   |   |   | 9 |   |
| F11      |   |   | 9 |   |   |   |   |   | 9 |
| **Σ**    | 1245 | 2790 | 3075 | 2415 | 989 | 1035 | 882 | 1764 | 378 |
| **Rank** | 5 | 2 | 1 | 3 | 7 | 6 | 8 | 4 | 9 |

**Where the engineering effort goes:** the Fact log (C3) ranks first, ahead of anything a user sees. It carries the rule that no person is in the record, it feeds every view, and it is what migrates at a Commitment, so its shape is the decision that is hardest to change later. The Record form (C2) and the Defect Board (C4) follow, and together with C3 they are a complete first version: a Team can record and see. The Defect Sheet (C8) is fourth. The trend, the Countermeasure line and the Recurrence link are small and come after. The first version should be C1 to C4 and C6; without the Countermeasure line a Defect never leaves the board.

## 8. Critical performance budget

| Rank | Function | Target | Watched on | If we miss it |
|------|----------|--------|------------|---------------|
| 1 | F1 Record in one line | ≤ 60 s on a phone | timed by the tool from opening the form to saving, shown as one median for the board, never per person; and five people timed on first use | remove the optional Job from the form; if still missed, ask only for the line and get the kind of finder afterwards, on the board |
| 2 | F3 No person in the record | 0 person fields | a test that fails the build when the Fact log gains a field for a person; a reading of twenty real Defects for names typed into the free text | the form says what to write ("what you saw of the work"); the Team can edit a line; if names keep appearing, the board stops showing the free text in wall mode |
| 3 | F4 Seen at a glance | ≤ 5 s, legible at 3 m | three people outside the Team are shown the wall screen and asked where the Defects are found | cut the board down to four large counts with the oldest waiting Defect of each Category |
| 4 | F9 Defect Sheet | ≤ 10 min for five lines | timed on the first ten Sheets written | cut it to three lines: why it was made, why it passed, what changed |
| 5 | F2 No setup | first Defect ≤ 2 min after landing | first-use test with a Team Leader who has never seen the tool | open on a board that already holds three example Defects, cleared in one action |
| 6 | F5 Age of waiting Defects | 100 % shown, marked after 1 working day | the board itself; a check that no waiting Defect lacks an age | fall back to calendar days when no Working Calendar is set |

## 9. Tradeoffs — Got / Paid / ADR

| ID | Tradeoff | Got | Paid | ADR |
|----|----------|-----|------|-----|
| T1 | A board reached by a link, with no accounts, over sign-in | a Team starts in two minutes; recording asks nothing about the recorder | anyone holding the link reads and records; no way to remove one person's access except a new link; departs from the platform rule that nobody records without signing in | ADR-0004 |
| T2 | Category from "who found it", one choice, over asking where in the flow it was found | no judgment for the finder, no extra field, a Category on every Defect | a Defect the Team finds itself after its Users already have it counts as A or B, though it reached them | |
| T3 | A log of dated facts on a server, over data kept in each browser or a synced document store | one board shared by a Team with no accounts; a history that cannot be rewritten; an export that is the store itself | a server to run; no recording while offline | |
| T4 | No author, no assignee and no "who made it" in the record, over storing them and hiding them | nothing to leak, export or ask for; people record without fear | nobody can go back to the finder for details; abuse of a link cannot be traced; the Team must already know which Team made a Defect | ADR-0003 |
| T5 | The Defect Sheet apart from recording, opened later, over one form | recording stays under a minute | some C and D Defects will never get their Sheet; the tool must show which ones lack it | |
| T6 | One fixed board of four columns, over a list with filters and sorting | the same picture for everyone, readable from across a room | no way to slice by date, Job or text on the board itself | |
| T7 | Shares per Category, over counts of Defects | shows finding earlier; does not reward recording less | a Team cannot read its volume of Defects at a glance, and a week with two Defects looks as loud as a week with forty | |
| T8 | A screen, over the paper board Nomura describes | history, Recurrences months apart, reach beyond one room | the physical presence that creates urgency; a Team that sits together may be better served by paper | |

### Tensions being watched (unresolved by design)

- **Urgency against blame in a Team of one or two.** The board never shows a person, but when a Team is one person, the board is that person's. Nothing is done about it, as decided for figures in general (ADR-0003). **Trigger to revisit:** a Team Leader reports that someone stopped recording because of the board.
- **Names typed into the free text.** The record has no field for a person, and the one line of text can still hold a name. The form says what to write and the Team can edit. **Trigger to revisit:** names found in more than one Defect in twenty.
- **A Defect found by the Team after its Users had it.** By T2 it is Category A or B. A monitoring alert on a live fault is counted as found early, which flatters the Team. **Trigger to revisit:** the Team's own review shows such Defects are common; then add a second choice, "had it reached Users?".
- **What "like an earlier one" means.** A person decides, by linking. Two people may link differently, and many Recurrences will go unlinked. **Trigger to revisit:** the board holds more than a few hundred Defects; then let a Machine propose candidates, with a person confirming.
- **The board as a count in disguise.** Four columns with cards in them can be read as a score even though no number is shown. **Trigger to revisit:** a Team is praised or blamed for the size of a column.
- **Which Team made it, with no Line.** Standalone, the board is one Team's and "the Team that made it" is assumed to be that Team. A Defect made elsewhere has no place to go. **Trigger to revisit:** a second Team of the same company starts a board.

## 10. Inconsistencies spotted and fixed

- **Defect Category C and D did not match Nomura.** The glossary had C as "after delivery, by the Line itself" and D as "its Customer or its Users". The user's reading notes give Nomura's four classes as in-process, internally found, externally found, and market. Fixed in CONTEXT.md: the Category is told by who found the Defect, with C the Customer and D the Users. This uses the Customer and User split the glossary already has, and it makes the Category a fact the finder always knows. It changes a term the user had confirmed, so it needs their confirmation.
- **A Defect was defined as a Piece.** A Team with no Line has no Pieces, and a failed backup is a Defect and no Piece. Fixed: "something a Team made or runs".
- **"Finished" in the definition of Defect** collided with the term Finished, the state of a Piece the Line has done all its work on. Fixed: "handed it on".
- **"Nobody records a Defect without signing in" against Standalone**, where "anyone" uses a tool and nothing needs the platform. Fixed: the rule is scoped to the platform, and a Standalone Defect Board is reached by a link (ADR-0004).
- **Two new terms were needed**: Defect Board and Recurrence. Both are now in CONTEXT.md.
- **Nomura's board is kept by a quality department; ours by the Team.** Not changed: a Standalone Team has no such department. Recorded so the difference is a choice and not an oversight.
- **Nomura's teams write by hand, to avoid typing getting in the way.** The tool asks for typing. Not resolved; it is T8, and the reason F1 has the tightest target in the budget.

---

## How to keep this honest

- When a new ADR lands → add its components to §7 and re-score affected rows.
- When a spike / measurement returns numbers → update §3 benchmarks and §8 `Target` / `Watched on`.
- WHATs change rarely; HOWs change with each release; matrices are recomputed
  when either side changes.
- If a section becomes empty after edits, delete it — empty sections lie.
- The weights in §1 were proposed, not agreed. When the user sets them, recompute §5 and §7.
