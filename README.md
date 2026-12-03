# IWSBP Authors Atlas

**Open the atlas: https://zebozebo702.github.io/IWSBP_Atlas/**

A map of the people of the **International Workshop on Boolean Problems (IWSBP)**,
held every two years since 1994: in Freiberg (Saxony, Germany) until 2016, in Bremen since 2018.

- Every circle is a person who wrote a paper, gave a talk or chaired a session at IWSBP.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's IWSBP papers, talks and co-authors.
Type a name or a word of a title in the search box.

## What is inside

| | |
|---|---|
| Workshops with a programme | 17 of 17 (IWSBP 1994 to 2026) |
| Papers | 330 |
| Keynotes, invited and other talks | 14 |
| Authors of papers | 308 |
| Speakers and session chairs without a paper | 15 |
| Co-author links | 482 |

The exact numbers of the current build are in [`data/stats.json`](data/stats.json).

## Where the data come from

Only from **public pages**:
- IWSBP 2018-2026: the programme pages of the workshop at the University of Bremen
  (https://www.informatik.uni-bremen.de/iwsbp/);
- IWSBP 1994, 1996, 2006, 2008, 2012: the old pages of the workshop at TU Freiberg
  (informatik.tu-freiberg.de/prof2/ws_bp<n>/), which are no longer online, read in the copies
  kept by the Internet Archive (web.archive.org);
- IWSBP 1998, 2000, 2002, 2004, 2010, 2014, 2016: the tables of contents of the printed proceedings
  ("Boolean Problems", edited by Bernd Steinbach, Freiberg University of Mining and Technology),
  scanned by the German National Library (d-nb.info) and by TIB Hannover (gbv.de).

Each programme was copied by hand into a small text file in [`data/programs/`](data/programs/);
the first lines of every file say which page it was copied from, when, and which typos
(or errors of text recognition of a scan) were corrected.
Dates and places of the workshops are in [`data/workshops.yaml`](data/workshops.yaml).

## What is missing

- **IWSBP 1994-2016**: the sources list the papers only; keynotes, sessions and chairs are mostly
  unknown. The 2012 list is the *preliminary* programme. Until 2010 many names are printed with initials only.
- **IWSBP 2018**: the programme names no session chairs and no keynote titles.
- Affiliations are not recorded.

If you have an old programme or the proceedings, please open an issue.

## How a person is found

IWSBP papers are not listed in dblp, so a person is found **by the name as printed**.

1. The same name (ignoring accents, dots and capital letters) is the same person.
2. Short and long spellings of one name are joined: "B. Steinbach" and "Bernd Steinbach"
   are one circle. This happens only when there is exactly one way to do it.
3. Cases that a computer cannot decide were checked by hand (co-authors, topic, university)
   and written in [`data/people.yaml`](data/people.yaml) with the evidence:
   `same` joins spellings ("Görschwin Fey" = "Goerschwin Fey"), `different` keeps them apart.
4. Names that may still need a look are written by the build to `data/name-review.md`, a working list kept out of this repository.

Every person has a label **"How sure"**:
- **sure**: one spelling, or short and long spellings that share co-authors, or checked by hand;
- **check**: a short spelling joined to the only matching full name, but with no shared
  co-author; or a speaker / session chair with no paper;
- **unsure**: initials that fit several people.

Found a mistake (two people joined, or one person split in two)? Open an issue or
a pull request that adds a line to `data/people.yaml`.

## One of several conference atlases

This atlas is built with the same tools and the same data format as the
[IWLS Authors Atlas](https://github.com/ZeboZebo702/IWLS_ATLAS). Every build also writes
[`docs/exchange.json`](docs/exchange.json) in the shared format described in
[`CONFERENCE-ATLAS.md`](CONFERENCE-ATLAS.md), so that a combined atlas can follow one person
across conferences.

## Files

| File | What it is |
|---|---|
| `data/atlas.yaml` | settings of this atlas: name, links, texts of the page |
| `data/programs/iwsbp<year>.txt` | the programme of one workshop ([format](data/programs/README.md)) |
| `data/workshops.yaml` | number, year, dates, place and web page of every IWSBP |
| `data/people.yaml` | decisions checked by hand: same person / different people |
| `data/authors.csv` | one line per person: name, other spellings, papers, co-authors, group |
| `data/papers.csv` | one line per paper, talk or session |
| `data/layout.json` | positions of the circles (kept between builds) |
| `docs/index.html`, `docs/atlas.js` | the web page (served by GitHub Pages) |
| `docs/exchange.json` | all data in the shared format of the conference atlases |
| `tools/` | the scripts below |

## Building it again

```
pip install -r requirements.txt
python3 tools/check_atlas.py           # are the data files correct?
python3 tools/build_atlas.py           # build docs/atlas.js, docs/exchange.json, data/*.csv, data/stats.json
python3 tools/build_atlas.py --layout  # the same, with new positions for everyone
```

The page uses [vis-network](https://visjs.github.io/vis-network/) for the drawing.

## Visit counter

The page counts visits with [GoatCounter](https://www.goatcounter.com/). It sets no cookies and
stores no personal data: only the page, the site a visitor came from, the country, the browser
and the screen size.
