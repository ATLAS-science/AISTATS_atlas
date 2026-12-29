# AISTATS Authors Atlas

**Open the atlas: https://atlas-science.github.io/AISTATS_atlas/**

A map of the people of **AISTATS, the International Conference on Artificial Intelligence and Statistics**: the meeting where
statistics (how to draw conclusions from data that are never complete or exact) meets artificial intelligence (how to make a
computer learn from such data). For example: from the records of a thousand patients, how sure can a computer be that a new patient is ill?

- Every circle is a person who took part in AISTATS.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's AISTATS papers and co-authors.
Type a name or a word of a title in the search box.

## What is inside

The 25 conferences from 1995 to 2026 (every second year until 2009, every year since then). Until 2003 the meeting was called
"International Workshop on Artificial Intelligence and Statistics"; it is the same meeting.

- **Papers**: all papers of the proceedings. Only a few of them are given as talks; for those the person card names the session,
  for example "Gaussian processes". The others were shown as posters.
- **Breaking-news and late-breaking posters** of 2010, 2012 and 2014, and the **journal papers** presented in 2025.
- **Invited talks**, **tutorials**, **panels**, highlight talks, mentoring talks and the talks about papers that passed the **test of time**
  (honoured ten years later), and the **chairs** of the sessions where the programme names them.
- **Workshops**: 4 workshops that were held only together with AISTATS are atlases of their own, because they have their own
  organizers. The list is in [WORKSHOPS.md](WORKSHOPS.md).

The exact numbers of the current build are in [`data/stats.json`](data/stats.json).

## Where the data come from

- [dblp](https://dblp.org/db/conf/aistats/), the computer science bibliography (dump of 2026-12-28, licence CC0).
  dblp gives every author an id of their own, so two people with the same name stay two circles.
- [PMLR](https://proceedings.mlr.press/), the open proceedings: the contents pages of all years were compared with dblp on 2026-12-29.
  They agree in every year but two. For 1995 dblp has only the book of selected papers (Springer, "Learning from Data"), so the 63 papers
  of the proceedings are taken. The 588 papers of 2026 were not in dblp yet (`data/sources/extra.tsv`). For 1999 PMLR has 20 papers, dblp all 45.
- [aistats.org](https://aistats.org/) and [virtual.aistats.org](https://virtual.aistats.org/): sessions, chairs, invited talks, tutorials
  (`data/sources/talks.tsv`, `chairs.tsv`).
- The workshops: [PMLR volume 16](https://proceedings.mlr.press/v16/) for 2010, the web pages of the workshops for 2026.

## What is missing

- The meetings of 1985, 1989, 1991 and 1993: only books of selected papers were printed.
- The invited talks and sessions of 2007, and the sessions of 1995, 1997, 2003, 2005 and 2020.
- The session chairs of 1995-1997, 2001-2007, 2017, 2019-2023 and 2025.
- The titles of the invited talks of 2003 and 2026.
- Poster sessions that have only a number are not named here.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page, or open an
[issue](https://github.com/ATLAS-science/AISTATS_atlas/issues).

## Files

| File | What it is |
|---|---|
| `docs/` | the web page and its data |
| `data/programs/aistats<year>.txt` | the papers of one conference, one line each, with the sections of the proceedings |
| `data/workshops.yaml` | the list of conferences: number, dates, place |
| `data/sources/parts.tsv` | which works belong to AISTATS, their kind and section |
| `data/sources/extra.tsv` | the works dblp lacks |
| `data/sources/talks.tsv`, `chairs.tsv` | invited talks, panels, tutorials; session chairs |
| `data/sources/workshop-*.tsv`, `hosts.tsv` | the workshops and what was given there |
| `<workshop>/data/`, `docs/<workshop>/` | the data and the page of one workshop |
| `tools/import_workshops.py`, `tools/build_workshops.sh` | write and build the workshops |
| `tools/import_dblp.py` | writes the programme files |
| `tools/build_atlas.py`, `tools/check_atlas.py` | build and check the atlas (the same in all [conference atlases](CONFERENCE-ATLAS.md)) |

To rebuild: `pip install -r requirements.txt`, then `python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
