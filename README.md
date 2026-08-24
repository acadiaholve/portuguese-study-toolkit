# European Portuguese Study Toolkit

Free, open browser materials for learning **European Portuguese** (Português de
Portugal): 24 study guides covering A1 and A2, and 16 practice tools that run in any
browser. Built by two sisters teaching themselves the language. See `CONTRIBUTORS.md`
for how the work is divided.

**▶ Live site:** not published yet. This repository is being finished first. The link
goes here once GitHub Pages is turned on.

No sign-up, no ads, no tracking. Everything runs in your browser and works offline once
the page has loaded. Written for English speakers, and specifically for the Portugal
forms, since most apps and courses default to Brazilian Portuguese. Where a Brazilian
form differs, it is marked with a **BR** tag so you can recognize it without learning it
by mistake.

## Before you rely on any of this

**No native European Portuguese speaker has read these guides yet.** They are written by
learners, for their own study, and a native reader is planned before the site is shared
beyond the family. Until that happens, treat this as a study record rather than a
reference, verify any uncertain form against a Portugal-specific source, and expect the
errors to be ours. `CONTRIBUTORS.md` says the same thing and is the authoritative
statement of review status.

## The study guides

Twenty-four guides in `sessions/`, in order. Each one is a single printable page with
explanation, tables, worked examples, and a self-check.

**A1 (foundation), Sessions 1 to 14** move from sounds and the alphabet through ser and
estar, articles and gender, numbers and dates, the present tense, prepositions and
contractions, family, daily routine, food, shopping, the house, directions and
transport, and close with a review of questions, negation, and estar a plus infinitive.

**A2 (building), Sessions 15 to 24** cover the pretérito perfeito, the imperfeito and
the contrast between the two, object pronouns and European enclitic placement,
demonstratives, comparatives and superlatives, the future, health and the imperative,
work and formal register, and finish with two guides built around the CIPLE exam format,
the last of which is a full mock under timing.

## The tools

Sixteen tools in `tools/`, each in its own folder.

| Tool | What it does |
|---|---|
| `verb-trainer` | Conjugation practice by tense and verb group |
| `conjugation-guide` | Reference tables for the tenses taught in the guides |
| `flashcards` | Vocabulary by topic, with pronunciation hints for English speakers |
| `pronunciation` | Sound rules and the sounds English speakers get wrong |
| `ser-estar` | Drill on the distinction, in context |
| `prepositions` | Prepositions and the contracted forms |
| `gender-agreement` | Noun gender and adjective agreement |
| `numbers-time-dates` | Numbers, telling time, and dates |
| `imperfect-past` | Imperfeito practice, and imperfeito against pretérito |
| `sentence-builder` | Word order and sentence construction |
| `situational-phrases` | Set phrases for real situations |
| `shopping-clothing-colors` | Shopping, clothing, and color vocabulary |
| `listening-trainer` | Listening practice at A1 and A2 |
| `listening-exam` | Listening in the CIPLE A2 format |
| `reading-writing` | Reading and writing in the CIPLE A2 format |
| `speaking-practice-pack` | Speaking practice for the CIPLE oral |

## Who this is for

Anyone learning European Portuguese, and particularly English speakers preparing for the
CIPLE. The guides and tools are organized toward the public CEFR descriptors for A1 and
A2. That is an alignment to a published framework and not a certification, a placement,
or any kind of official assessment. See `CEFR-ALIGNMENT.md`.

## Using it

Download the files and open `index.html` by double-clicking, or open the live site once
there is one. There is no install and no internet connection needed after the page
loads.

The guides are designed to print cleanly, so a session can be worked on paper.

## For other learners and contributors

This project is open source under the MIT license, so you are free to use, copy, and
adapt it. If you are studying European Portuguese and want to add your own vocabulary or
correct something, you are welcome to.

Some tools keep their vocabulary and verbs in one clearly labeled list near the top of
the file, which makes adding material mostly copy and paste. The verb trainer is the
clearest example, and `tools/verb-trainer/instructions.html` documents exactly how to
extend it. The other tools were built at different times and do not all follow the same
pattern, so open the file and look before assuming.

**Corrections are welcome and expected.** If you find a Brazilian form that is not marked
with a BR tag, or anything that a Portuguese speaker would not say, that is worth
reporting.

## How it grows

The intention is that material goes up one session or one tool at a time, each as its own
dated commit with a message naming what changed, so a person can look at any commit and
see what was added and why.

Version control began part way through this project. The toolkit was built from June 2026
onward, and the first commit therefore contains work already done rather than a blank
start. `HISTORY.md` records what was built when, from the file evidence, and `CHANGELOG.md`
carries the dated log.

## Structure

```
index.html                     landing page linking to every guide and tool
sessions/                      24 study guides, a1-session-01 through a2-session-24
tools/                         16 practice tools, one folder each
  <tool-name>/index.html
LICENSE                        MIT, free to use and adapt
README.md                      this file
HISTORY.md                     when the project was built, and why the first commit is large
CHANGELOG.md                   dated log of what was added
SETUP.md                       how this site is published and maintained
CEFR-ALIGNMENT.md              how the guides map to the A1 and A2 descriptors
CONTRIBUTORS.md                who built what, how credit is recorded, and review status
.gitignore                     keeps macOS and editor clutter out of the repository
```

## A note on privacy

No personal data is collected or published. If a tool remembers your progress at all, it
stays in your own browser and is never uploaded anywhere.
