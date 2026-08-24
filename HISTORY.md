# Project history

This repository begins its version-control history in August 2026, but the project
itself began in June. This file records what was built when, so the git log is not
mistaken for the whole story.

Every date below comes from filesystem timestamps on the original files, which are
preserved in this project's working archive, and from changelog entries written at
the time. Nothing here is reconstructed from memory.

---

## June 2026 — the build

**22 June.** First files: interactive flashcards for two sessions.

**23 June.** The shape of the project appears in a single day. A landing page, the
vocabulary flashcards tool, a numbers-and-time drill, a situational-phrases tool, the
first changelog, the first CEFR alignment document, and a setup guide. Also the
instructions page for the verb conjugation trainer, written to explain how to add each
new session's verbs to the tool as the course progressed.

**25 and 26 June.** A workflow guide, a tool-build specification, and the first study
guide, Session 1 on sounds, the alphabet and greetings, drafted several times over.

**27 June.** Thirteen more A1 study guides, Sessions 2 through 14, covering pronouns,
ser and estar, articles and gender, numbers and dates, the present tense, ter and ir,
prepositions and contractions, family, daily routine, food, shopping, the house, the
town, and estar a plus infinitive. The repository attribution policy was written the
same day.

**28 June.** All ten A2 study guides, Sessions 15 through 24, covering the pretérito
perfeito, the imperfeito, object pronouns and enclisis, demonstratives, comparatives,
the future, health, work and formal register, and the two CIPLE examination sessions.

By the end of June the full 24-session curriculum existed in draft, along with the
landing page and the first tools.

## July and August 2026 — tools and consolidation

**9 July.** Flashcards for a further session.

**27 July.** The verb conjugation trainer itself, the tool the June instructions page
had been written for.

**10 August.** The learner-facing README.

**23 August.** A reconstruction. Fourteen tools that had been built but never installed
were moved into `tools/`, broken links were repaired, the landing page was rebuilt
around the A1 and A2 tracks, and `CONTRIBUTORS.md` was added. The changelog entry for
that day records the detail.

## 24 August 2026 — the conform and accuracy pass, and version control

A pass over the whole repository began: house style, accessibility, and a per-session
check of the Portuguese itself. Sessions 1, 2 and 3 and the landing page were the first
through it. Several accuracy errors in the guides were corrected, and a contrast defect
affecting text colour across the repository was found and fixed.

**Version control starts here.** Everything before this date exists as files and as
dated changelog entries rather than as commits, which is why this document exists.
Every change from this point forward is recorded as its own commit on the day it was
made.

---

## A note on why the first commit is large

The first commit in this repository contains the whole toolkit, because the toolkit
already existed when version control began. That is a common shape for a project that
starts tracking partway through, and it is stated here rather than left to be inferred.

The alternative would have been to date the early commits to match the work. That would
have made the log easier to read and less true, so it was not done.
