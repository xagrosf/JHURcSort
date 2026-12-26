# JHU RC Sort: lecture tags for AnKing

Adds tags to the AnKing cards you already have, so you can study them by JHU lecture.
You need Anki on a computer and the AnKing Step Deck. You don't need AnkiHub.

## Get the tags

Give this to a coding agent, such as Claude Code:

> Follow AGENTS.md in https://github.com/xagrosf/JHURcSort to add the lecture tags to my AnKing deck.

To do it by hand, follow the steps in [AGENTS.md](AGENTS.md#steps) yourself.

The tags appear in Anki's Browse window under `JHU_RC_Sort`. Only tags change: your cards,
scheduling and review history stay as they are. You can undo it at any time.

**If you sync the deck with AnkiHub:** a later AnkiHub sync can remove these tags. If that
happens, run the script again.

## Units

<!-- units:start -->
| Unit | Script | Lectures | Notes | Updated |
|---|---|---|---|---|
| OSFM NSS Neuroanatomy | [`nss_neuroanatomy.py`](scripts/nss_neuroanatomy.py) | 25 | 979 | 2026-12-26 |

How accurate each unit is:

- **OSFM NSS Neuroanatomy** (from RC's set): 379 notes came from an earlier slide-matched tag set. The other 600 were assigned from each card's opening line and were not checked against slides.
<!-- units:end -->

Lecture numbers follow the course, so a number is skipped when a lecture has no cards here.

## Updates

When a unit's date changes, get the new script and run it again. It replaces that unit's old tags.

To add or update a unit, see [MAINTAINING.md](MAINTAINING.md).
