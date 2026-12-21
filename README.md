# Parallax

[![English](https://img.shields.io/badge/English-1F3A5F?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

The State's and the City of Launceston's public address records, reconciled for the teams who join them: 88% agree exactly, and every difference is named. **Research**: a one-off check on real open data, published as aggregates only.

| | |
|---|---|
| **Problem** | In Tasmania, councils assign addresses and pass them to the State, and both publish their own version, but nobody publishes how far the two agree. Anyone who joins them finds out one mismatched address at a time. |
| **What I built** | A read-only reconciliation pipeline: it takes a fixed snapshot of each side's public data, pairs records only where a council parcel covers a State address point, compares number, street and locality, and sorts every difference into one of seven named categories (using category ideas from the open-source vicmap2osm). Only aggregate tables, a report and maps that pass a publish check leave the project. |
| **Key choice** | Pair by location, not by ID, because the two sides' property numbers never match; do not decide which side is right, because both may be wrong; and no AI model makes any judgement: fixed rules draft each note and a person approves. |
| **Results** | Of 36,578 State address points in the Launceston municipality, 88.46% match the council parcel covering them exactly (all of number, street and locality agree) and 4.37% really differ (full run, 22 Nov 2026); another 7.16% differ only in how a unit or number range is written. 609 automated tests pass. |
| **My part, AI's part** | An AI coding agent (Claude Code) wrote the code. I set the spec and the rules, decided how each result is checked, and accepted or rejected every change. Here, each stage is reviewed by separate AI reviewers that can only read, a stage counts as done only when I accept it, and whether and how finely data is published is my call. |
| **What went wrong, and limits** | The first closing review found three problems in the already-published tables, including overlapping council parcels counted several times over; all were fixed the same day and tests added. Limits: one council only; the review queue is not yet approved by a person; both sides' geometry appears to come from the same cadastre, so 88% agreement is not two independent measurements agreeing. |
| **Tools** | Python · DuckDB · Shapely · pytest · Claude Code |

<table>
<tr>
<td align="center"><a href="https://zeeekrom.github.io/parallax-showcase/film/"><img src="film/preview.jpg" alt="Product film" width="360"></a><br><b>Product film</b> · 0:54</td>
<td align="center"><a href="docs/poster.jpg"><img src="docs/poster.jpg" alt="One-page poster" width="143"></a><br><b>Poster</b></td>
<td align="center"><a href="docs/report/RECONCILIATION_REPORT.md"><img src="docs/report/maps/divergence.en.png" alt="Map from the public report" width="337"></a><br><b>Report</b></td>
</tr>
</table>

**What you can check**

- **Pairing is a yes-or-no test.** A state address point is paired with a council parcel only when the parcel covers it: no tolerance, no nearest guess. → [report, Scope](docs/report/RECONCILIATION_REPORT.md#scope)
- **Every difference has a name.** Seven categories, applied to both sides and counted for each. → [categories table](docs/report/data/categories.csv)
- **No state record is published.** The public tables are counts, no finer than street level; counts of 1–4 show as "<5". → [the five public tables](docs/report/data/)
- **It says where it might be wrong.** → [report, "Where I might be wrong"](docs/report/RECONCILIATION_REPORT.md#where-i-might-be-wrong)

Independent project on real open data, published as aggregates; source, method details and a code walkthrough available on request — [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com). → [Status, data and terms](#status-data-and-terms)

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and selected code. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/p8/)

## The problem

In Tasmania, councils give properties their addresses and pass them to the State, which publishes them on theLIST and feeds the national address file. Both publish their own version, openly. Nobody publishes how far the two agree.

Anyone who joins the two — for a service area, a mail-out, an emergency map — finds out the hard way, one mismatched address at a time. Parallax measures it once, for a whole municipality, and sorts what it finds.

## Who it is for

| Who | What Parallax gives them |
|---|---|
| Council and state address teams | Where their record and the other side's disagree, by category and by locality |
| Teams that join council and state data | How far the two can be used together, and which differences matter |
| Data quality and governance leads | Which differences look like defects and which are just two ways of writing the same address |

## One example, start to finish

An illustrative address; no real record is shown.

1. **Two records.** The State has a point for *Unit 3, 12 Example Street*. The council has one parcel for *12 Example Street*.
2. **Paired by place.** The point falls inside the parcel, so the two are compared. Property numbers can't link them: the two systems' numbers never match.
3. **Compared field by field.** Street and locality agree; the unit does not. The State lists each unit, the council draws one parcel for the building.
4. **Named.** It goes into the "differs only in how a unit is written" group — most likely not an error on either side.
5. **Checked by a person.** It joins a review class; a person approves or rewrites the class.
6. **Counted.** It adds one to its locality's count. If that count is 1–4, the public table shows "<5".

## How it is kept honest

- **Neither side is the truth.** Both records may be wrong; the report says what that means for each category.
- **No guessing in the main check.** A point is paired only if a parcel covers it.
- **Nothing leaves without passing the publish gate.** No state record values, nothing finer than street level, small counts hidden.
- **No model decides anything.** Every judgement is drafted by fixed rules and waits for a person.
- **Every number traces back.** Every run is logged, so a figure can be traced to the exact data it came from.
- **Checks run on every change.** The automated tests run on every change.
- **Little to attack.** It runs no online service and holds no passwords or keys.

## What it found

Inside the Launceston municipality, 36,578 state address points:

| | Points | Share |
|---|---:|---:|
| Match the council parcel exactly | 32,358 | 88.46% |
| Differ only in how a unit or number range is written | 2,620 | 7.16% |
| Really differ | 1,600 | 4.37% |

- **Location is the only link.** In 32,358 exact matches, the council's property number never equals the State's.
- **Council parcels overlap.** At least 1,358 overlap another; most look like units drawn over the same land.
- **House numbers differ for 1,194 points**, streets for 572, localities for 127. Which side is right is not known.

The full numbers, maps and limits are in the [public report](docs/report/RECONCILIATION_REPORT.md) ([简体中文](docs/report/RECONCILIATION_REPORT.zh-CN.md)).

## What works today

- **Working:** the full run for Launceston — extraction, pairing, the seven categories, the review queue, and the public report, tables and maps. 609 automated tests, and each stage independently reviewed before it was accepted.
- **Not finished:** a person has yet to approve the review queue class by class (11,586 records in 135 classes, with 699 sample records to read); later stages are still to come.

## Want to see more?

The source code, the pairing and category rules in full, the decision records, the tests and a code walkthrough on a call are not published here. They are available on request — [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Methods borrowed with thanks from G-NAF's processing description, `vicmap2osm`, the ABS Data Quality Framework and `publicdata.au`.

## Status, data and terms

Stage S3 (reconciliation engine and report) complete. An independent portfolio project: not an official product of Land Tasmania, the Department of Natural Resources and Environment Tasmania, the City of Launceston or the Australian Bureau of Statistics, and **no data custodian has endorsed it**.

| Source | Licence | Used here |
|---|---|---|
| City of Launceston `Address` (property polygons) | CC BY 4.0, "City of Launceston" | Counts derived from it |
| LIST Address Points and Local Government Areas, ©State of Tasmania | CC BY 3.0 AU badge in the layers' copyright text; whether it is a licence grant is under review | Aggregates only |
| ABS ASGS Edition 3 (2021) LGA and Suburbs and Localities | CC BY 4.0 | Map boundaries |

No individual address, coordinate or identifier from either source appears in this repository. The film has its own [terms and credits](https://zeeekrom.github.io/parallax-showcase/film/terms.html).

© 2026 Parallax. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted, and the project's code and design may not be rebuilt, whether by hand, with automated tools or with AI cloning tools. The content may not be scraped, bulk-downloaded or used to train or evaluate AI models. Uses the law already allows, such as fair dealing for review or news reporting, are not affected. Sharing links is welcome. The public data credited above keeps its own licence.
