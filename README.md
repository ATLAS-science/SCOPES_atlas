# SCOPES Authors Atlas

**Open the atlas: https://atlas-science.github.io/SCOPES_atlas/**

A map of the people of **the International Workshop on Software and Compilers for Embedded Systems (SCOPES)**: a workshop on programs for the small computers inside phones, cars and washing machines, and on the compilers that translate these programs into machine code.

- Every circle is a person who wrote a paper or gave a talk at SCOPES.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's SCOPES papers and co-authors.
Type a name or a word of a title in the search box.

## Where it met

It was held together with DATE from 2007 to 2009, with the conference LCTES in 2002, and on its own in the other years, most often in Sankt Goar on the Rhine. It has its own organizers and programme committee.

| Host | Conference | Years |
|---|---|---|
| LCTES | ACM Conference on Languages, Compilers, and Tools for Embedded Systems | 2002 |
| DATE | Design, Automation and Test in Europe | 2007-2009 |
| (none) | held on its own | 1994, 2003-2005, 2010-2021 |

In the [joint atlas of all conferences](https://zebozebo702.github.io/Atlas_Science/) the SCOPES galaxy
lies inside or partly inside the galaxy of DATE, as much as its share of the editions with a known programme held there.

## What is inside

The papers, posters and talks of every edition that could be found (see `data/workshops.yaml`). The exact numbers of the
current build are in [`data/stats.json`](data/stats.json).

- **Papers** come from dblp, which gives every author an id of their own, and from the programme pages of the workshop.
- **Posters** make co-author links like papers, but are counted apart.
- **Talks** (keynotes, invited talks, panels) come from the programme pages.
  They are shown with a label and counted apart from the papers.
- **Not complete yet**: the editions before 2002, and the keynotes, sessions and session chairs of all years.
## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, record of the proceedings |
| `data/sources/items.tsv` | one row per paper, poster or talk: edition, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each edition, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
