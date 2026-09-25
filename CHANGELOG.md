# Changelog

All notable changes to the European Portuguese Toolkit are recorded here,
newest at the top.

## 2026-09-17

### Guides: a cultural note for Session 6, and place names added to the Session 3 note
Session 6 gains a cultural note on vou ali e ja venho, the sentence a person says stepping away from a counter or a table. It is built from the session's own present tense tables rather than placed beside them: vou comes from the ir table in section 2 and venho from the vir row of the eleven-verb reference table in section 3, so the note demonstrates the grammar the session has just taught.
The point the note teaches is ja. Alone it means already, but in front of a present-tense verb of coming or going it points forward rather than back, so ja venho is I am coming right away and not I have already come. An English speaker reads already and takes the sentence as finished business. The note carries ja vou and ja esta as the same pattern, and closes on ali, which names no place and does no work beyond not far. Before this change ja appeared once in the whole guide, inside the saudade note, and was taught nowhere.
Session 3 already held a cultural note on the article in front of a person's name. It covered names only. The article in front of a place name was covered nowhere: the threads section routes countries forward to Sessions 2 and 7, and city names were routed nowhere at all. The note gains a second card rather than a second note, and the section heading widens to match what it now holds.
That card is built entirely from forms the toolkit already teaches. Sou do Porto is in this guide, Vou a Lisboa is in Session 6, and em Portugal is the contrast between them. The wider question of which cities and which countries take an article is not asserted, because it is a claim about Portuguese usage that no source in this repository supports. It goes to the native reader instead.
Neither card changes any rule, table or exercise. No tool commit follows, since no tool asserts anything about either note.
Measured: 3 files, 25 insertions, 1 deletion.

### Conjugation guide: the look-alike group renamed, and ir named in its note
The irregular tab groups vir, ver and ler under a heading that read 'go' look-alikes. None of the three means to go. ir does, and it sits two groups above among the everyday workhorses, so the heading named a verb that is not in the group and is not on that part of the screen. The note under the heading made a different claim, that the three are easy to mix up with each other, which is the claim the three tables beneath it support.
The heading now reads Easy to confuse (vir, ver, ler). That is the shape the stem-changer group beside it already uses: what the group is, then the verbs in it.
What the old heading was reaching for is true of two of the three and worth keeping, so it moves into the note, where the learner reads it as prose rather than as a label. vai, vem and vê look alike, and so do vão, vêm and veem. The note now names ir and says where to find it. ler belongs with the other two through lê and leem rather than through any resemblance to ir.
Nothing else in the tool changes. The five groups, the eleven verbs and every present and past form stand as they were. Session 6 teaches the same confusion from the guide side, in the box that keeps vem, vêm, veem and leem apart, and that box is untouched.
Measured: 2 files, 10 insertions, 1 deletion.

## 2026-09-16

### Guides: Session 6 credits the conjugation guide with all eleven verbs
The Session 6 tools box sent the learner to the conjugation guide for the first eight verbs only, ter to dar, because that tool had not been checked for ler, saber and dizer. It has now been read. Its irregular tab holds all three in a present and past table, all eleven verbs of the Session 6 table are there, and every present form matches the form the guide teaches. The sentence now credits the conjugation guide with all eleven, beside the verb trainer.
The sentence was true before this change and said less than the tool holds, so this is a completeness repair rather than a correction. The tool does not change, so no tool commit follows.
Measured: 2 files, 6 insertions, 1 deletion.

### Verb trainer: saber and dizer tagged to Session 6, and esperar to Session 21
Session 6 now teaches the present tense of saber and dizer, and Session 21 now teaches the tu and polite commands of esperar, so three tags in the bank are stale. saber and dizer move from 15 to 6, which puts their present and past forms inside Up to 6 beside the other irregulars of that session. esperar moves from 99 to 21, beside falar and abrir, the other two verbs whose entries hold only the imperative.
The helper line under the scope chips and the matching sentence in the setup walk-through both said five verbs no session introduces yet, and the helper line named esperar last among them. Both now say four, and the list drops to sair, dormir, dever and precisar. The 99 convention stands, and those four still reach the learner only through All.
The chips print no counts, so nothing else on the screen moves. Counted from the session numbers in the built file, Up to 6 now holds 17 verbs, Up to 14 holds 20, Up to 21 holds 23, and All holds 27. Imperative with any chip below Up to 21 still finds no verbs, and Start says so.
The example block in the instructions that shows esperar with all three tenses is a template for adding a verb and carries no session number, so it stays as written.
This commit lands behind the guide commit. The tool asserts that a session introduced each verb, so the script refuses to write unless both guides in HEAD already hold the teaching and nothing under sessions or in the changelog is still uncommitted.
Measured: 3 files, 13 insertions, 5 deletions.

### Guides: saber and dizer taught in Session 6, and esperar in Session 21
Two content gaps are closed. The present tense of saber and dizer was taught in no guide, although both verbs enter the course in the Session 15 irregular pretérito table and the verb trainer asks for their present forms. The imperative of esperar appeared in no guide, although Sessions 21 and 22 both tell the learner that the trainer drills its commands.
saber and dizer go into Session 6, which already holds the irregular present tense table, rather than into Session 15, which teaches a past tense and would arrive fourteen sessions after a learner first meets não sei in Session 1. The table gains the rows saber, sei, sabes, sabe, sabemos, sabem and dizer, digo, dizes, diz, dizemos, dizem, placed after dar. The look-alike box gains the two eu forms that break the pattern the way faço does, sei and digo. Self-check item 9 now asks for the eu forms of saber and dizer beside fazer and ler.
The opening sentence of that section named six verbs besides ter and ir and said the table held eight, which stopped being true when ler was added on 13 September. It now names all nine and says the table holds eleven.
The Session 6 tools box said to practice the eight verbs with the verb trainer and the conjugation guide. The verb trainer holds the present tense of all eleven, so the sentence now says so. The conjugation guide was not re-read for this change, so the sentence credits it with the first eight only, ter to dar, which is what it was checked against before.
esperar goes into Session 21. The polite command table gains the row esperar, espero, espere, with Espere um momento as its example. The paragraph on the informal command gains esperas to espera beside falar, comer and abrir. A new self-check item 11 asks for both commands in a waiting room. The tools box already named esperar among the trainer's imperatives, and that sentence is now backed by the guide.
Example sentences that already used these forms stay as they are, among them Não sei in Session 1, Sabe onde fica in Session 13 and Diz-me in Sessions 10, 17 and 23. An example does not introduce a verb. Only a conjugation table, or a reference row with a gloss and at least one drill item, does.
The verb trainer still tags saber and dizer as Session 15 and esperar as 99. Moving those three tags, and the two lines that name the verbs no session introduces, is a separate commit into the tool, and it lands after this one because the tool asserts something about the guides.
Measured: 3 files, 26 insertions, 6 deletions.

## 2026-09-13

### Verb trainer: ler tagged to Session 6
Session 6 now teaches ler, with the full irregular present, a place in the look-alike box beside veem, and a drill item, so the tag of 99 the verb carried in the bank is stale. It moves to session 6, which puts it inside Up to 6 and every wider chip, beside ter, ir, fazer, poder, querer, ver, vir and dar.
The helper line under the scope chips and the matching sentence in the setup walk-through both said six verbs no session introduces yet, and the helper line named ler first among them. Both now say five, and the list drops to sair, dormir, dever, precisar and esperar.
The 99 convention itself stands and the instructions keep it. Five verbs still carry it, and each is still reachable only through All.
This commit lands behind the guide commit rather than beside it. The tool asserts that a session introduced the verb, so the assertion cannot be published before the session holds the teaching. The script refuses to write unless the Session 6 guide in HEAD already teaches ler and nothing from that commit is still sitting uncommitted.
Measured: 3 files, 10 insertions, 3 deletions.

### Guides: ler taught in Session 6, and Session 16 re-cut onto taught verbs
The self-check in Session 16 asked the learner to produce forms of four verbs that no session teaches: cantar, jogar, ler and bater. A verb counts as introduced by the earliest guide that teaches it, meaning a conjugation table, or a reference row with a gloss and at least one drill item. An example sentence does not count. cantar appears nowhere else in the twenty-four guides. jogar has a single exposure line in the Session 4 table of day phrases. bater has one line of narrative prose in Session 15. ler has four example sentences and no paradigm anywhere.
The reverse question had never been asked. Every self-check in all twenty-four guides was read and every verb form they demand was measured against the rule. Session 16 holds the only exercise in the repository that asks for a verb the course never taught, and it asks for four of them. The other five verbs the trainer carries as untaught, sair, dormir, dever, precisar and esperar, are demanded by no exercise anywhere. They appear as example sentences, as a gloss inside a Spanish-interference note, and as one fixed exam instruction, all of which the rule allows.
ler is taught rather than avoided, because it is a frequent verb with an irregular present tense and the exam has a reading paper. It goes into Session 6, which already holds the irregular present tense table, rather than into Session 16, where only the regular imperfeito would have been covered and the irregular present would have become a new gap of its own. The table gains the row ler, leio, lês, lê, lemos, leem. The look-alike box gains leem beside veem, since neither carries a circumflex. Self-check item 9 now asks for the eu form of ler as well as the eu form of fazer.
The other three verbs carry no teaching weight in their sentences and are re-cut onto verbs the course teaches. Exercise A asks for trabalhar instead of cantar, which keeps the point about the accent on the nós form. Exercise B asks for ver instead of jogar, so the answer is via, which the same guide warns is the imperfeito of ver and not of vir. The knock at the door becomes an arrival, so the single finished event is chegou rather than bateu.
Exercise B keeps ler, and the item is sound now that Session 6 introduces the verb. The imperfeito lia follows the regular pattern Session 16 teaches, and the two worked examples that already use lia are supported rather than orphaned.
The verb trainer still tags ler as session 99, which means untaught. Correcting that tag and the three scope chip counts is a separate commit into the tool, and it lands after this one because the tool asserts something about the guide rather than the other way round.
Measured: 3 files, 20 insertions, 10 deletions.

### Verb trainer: the verb bank re-tagged to the course sessions
Every one of the 27 verbs carried a session number from the trainer's own eight-session scheme, which matched nothing a learner could look up in the course. Not one tag survives the re-tag. The scope chips read Sessions 1-3, Up to 6 and Up to 8 for the same reason, so they named sessions that did not exist.
A verb counts as introduced by the earliest guide that teaches it, meaning a conjugation table, or a reference row with a gloss and at least one drill item. Appearing inside an example sentence or a set phrase does not count. Session 2 states this rule about itself when it hands the learner Moro em and says the full present tense of morar arrives later.
Measured against the twenty-four guides: ser and estar are introduced in Session 2. morar, trabalhar, comer and partir in Session 5. ter, ir, fazer, vir, ver, dar, poder and querer in Session 6. levantar-se in Session 9. apanhar and ficar in Session 13, which is the session Session 2 defers ficar to. saber and dizer in Session 15, in the irregular pretérito table, since neither present tense is taught anywhere in the course. falar and abrir in Session 21, where the imperative is taught, which is the only tense their entries hold.
Six verbs are introduced by no session at all: ler, sair, dormir, dever, precisar and esperar. Each appears once or twice inside an example, a gloss in prose, or an exam instruction, and none has a paradigm, a reference row or a drill. They now carry session 99, which keeps them out of every numbered chip and inside All, and the helper line under the chips names them. The brief recorded a different six. apanhar has a vocabulary row, a trip-up tip about pegar and its own drill in Session 13, and morar is a named regular model in Session 5, so both are teachable. precisar and esperar are not, and neither was on the list.
The chips become Up to 6, Up to 14, Up to 21 and All, holding 14, 17, 21 and 27 verbs. Session 14 closes the A1 half of the course and Session 21 is the last session that introduces a verb. All stays the default, as it has been since the scope defect was repaired.
Start round did nothing at all when no verb matched the chosen tense and scope, silently. That combination was almost unreachable under the old tags and is easy to reach under the measured ones, because every imperative now sits at Session 21. Start now says that no verbs match yet.
The instructions gain the two sentences the tagging contract was missing. The walk through the setup screen never mentioned the scope filter at all, and nothing said what to do with a verb the course has not introduced.
No guide changes. All twenty-four were searched: not one names a chip label, and the twelve that describe the trainer name tenses or verbs instead. The landing page describes the filter as by how far you have studied, which stays true.
Measured: 2 files, 36 insertions, 32 deletions.

### Tools: British spellings replaced in learner text
Six British spellings in learner-visible text are now American, which is the standing rule for every document in this project. Three tool files change. Every edit is matched on its own full-line anchor rather than swept, and the token counts in each file are re-counted after the write, because the Portuguese word favor sits on the same lines as the English favour and must not move.
The pronunciation tool glossed pneu as tyre in its vowel table. It now reads tire.
The reading and writing tool described a task as asking for one clear favour, and the situational phrases tool wrote favour in four literal glosses of se faz favor. All five now read favor. The Portuguese favor on those same lines is untouched, twelve occurrences in the situational phrases tool and three in the reading and writing tool.
The sixteen tool files were screened first for the three words added to this rule on 13 September, capitalise, capitalised, cancelling and grey in learner-visible prose. None of the three appears anywhere in them, and neither does colour, centre, practise, nor an -ise or -isation ending. The only colour token is the localStorage key. The two words repaired here were found by widening the search past the recorded word list.
favour was already on that list, measured at six tokens across the repository on 24 August, and five of the six were still sitting in the tools. The residue check that closed the spelling campaign on 4 September reported nothing beyond the deliberate survivors, so its word list was narrower than the ruling it was checking. tyre was on no list at all, and the same search across the twenty-four guides and the landing page returns nothing, so this single token was the whole of it.
The deliberate survivors are untouched: the six aria-labelledby attributes, the localStorage key pt_s11_shopping_clothing_colours_v2, and the class names that carry grey. The --grey CSS variable is already zero under tools, retired in favor of --muted at an earlier commit.
Measured: 3 files, 6 insertions, 6 deletions.

### Prepositions: Porto takes its article, and the clock times contract
Sou de Porto is Sou do Porto in European Portuguese. Porto carries a definite article, so de contracts with it, the rule Session 3 introduces and Session 7 teaches in full, and the same rule the ser vs estar tool was repaired for. The sentence appeared twice, in the lesson table and as a drill item. The drill item now offers de as the tempting wrong answer and names the contraction in its explanation.
Two clock-time items assembled a as. The learner filled the blank in A loja abre ___ as nove and O filme é ___ as oito, and the accepted answer was a, so the finished sentence read a as nove. The tool's own contraction table gives a + as = às, its lesson example writes às três horas, and the first item's explanation already said às nove while marking a correct. Both items now put the article inside the blank, so the answer is às and a is one of the wrong choices.
A third item had the same fault and was not in the brief. Paguei cinco euros ___ o livro accepted por, which assembles por o livro against the tool's own por + o = pelo. The item exists to drill por against para, and every item in that group offers exactly those two choices, so the sentence is re-cut to Paguei cinco euros por isto, which is the example the lesson table itself uses. The choice stays binary.
The drill still holds twenty items, the three focus categories are unchanged, and the engine, the styles and the markup are untouched.
No guide documents or works around any of the three errors, and the phrase de Porto appears in none of the twenty-four guides. Sessions 7, 12 and 18 link the tool and the landing page describes it in one line. Each describes the contractions and the por against para choice, which stays true.
Measured: 1 file, 5 insertions, 5 deletions.

### Guides: British spellings replaced in learner text
Nineteen British spellings in learner-visible text are now American, which is the standing rule for every document in this project. Eleven guides change. Every edit is matched on an explicit anchor rather than swept, because centre sits inside Portuguese and English words that must not change, and grey sits inside CSS class names that must not change either.
Session 4 wrote Capitalise in the days-of-the-week note and capitalised in the months note. Session 23 wrote centre and centres in the CAPLE paragraph, and cancelling in the worked writing task.
The pronunciation legend said grey italic in Sessions 1 through 10 and gray italic in Sessions 11 through 24. The fourteen instances in the first ten guides now read gray, which is what the other thirteen guides have always said. The class names that carry grey are untouched, since they are not learner-visible and renaming them would change styling rather than text.
Only the twenty-four guides were screened. The tools and the landing page have never been screened against this rule.
Measured: 11 files, 18 insertions, 18 deletions.

### Ser vs estar: Porto takes its article, and fixed places take ficar
Estou em Porto is Estou no Porto in European Portuguese. Porto carries a definite article, so em contracts with it, the rule Session 3 introduces and Session 7 teaches in full. The sentence appeared twice, in the estar column of the Learn tab and as a drill item, and the drill item now names the contraction in its explanation.
The location tip said that Portuguese uses estar even for things that do not move much, and that O hotel está na praça is common. Session 2 tells the learner that the fixed location of a place or building takes ficar, and Session 13 says to save está for where something is right now in a changeable sense. The tip now says what the guides say: ficar for a building or a town, estar for a person or a movable thing.
The drill item that asked for está in O hotel na praça is replaced by O comboio na estação, so no item now asks the learner to choose estar for the fixed location of a building. The drill still holds twenty items, and the engine, the styles and the markup are untouched.
No guide documents or works around either error, so no guide sentence changes. Sessions 2, 8 and 14 are the three that link the tool, and each describes it as the choice between the two verbs, which stays true.
Measured: 1 file, 4 insertions, 4 deletions.

### Guides: flashcards linked from every session with a deck
Eleven guides now name flashcards in their tools box: Sessions 1, 2, 4, 8, 9, 10, 11, 13, 20, 21 and 22. Not one of them had ever linked it or mentioned it in any form, though its decks are keyed to their sessions. It was the only tool in the toolkit no guide reached.
Nine of those boxes told the learner that no tool drills something a deck now holds. Sessions 1, 2, 4, 10 and 21 said it of the letter names and greetings, the nationality forms, the days of the week, the food and drink words, and the health vocabulary. Each of those sentences now names the deck and says what it holds.
Four sentences keep a gap that the decks do not close. Session 8 keeps the three-way ser, estar, ter choice and the como é question split, and no longer calls the avô versus avó pair undrilled. Session 9 keeps pronoun placement and hearing a routine spoken. Session 13 keeps building a whole direction answer, because the deck holds the phrases and not the building. Session 20 keeps the simple future and the near future.
Sessions 11 and 22 gain the link and a description of their deck. Neither carried a sentence that needed repair.
Measured: 11 files, 22 insertions, 14 deletions.

### Flashcards: decks for the twelve vocabulary gaps
Seven decks are new, for Sessions 1, 2, 4, 8, 10, 20 and 21, and two existing decks are extended. Five decks become twelve, and 25 cards become 130. Every card is taken from the reference tables of the guide it belongs to, so the tool teaches no form the course does not.
Session 1 holds the twenty-six letter names, the time-of-day greetings and the how-are-you exchange. Session 2 holds the gendered nationality forms, Session 4 the days of the week, Session 8 the family words and the avô against avó pair, Session 10 the food, drink and café words, Session 20 the language of plans and intentions, and Session 21 the symptoms, the body parts and the pharmacy words.
The Session 9 deck gains eight daily-routine phrases and is retitled Daily routine and how often. The Session 13 deck gains six direction answers and is retitled Transport and directions.
Six gaps a deck cannot close stay open: the three comparatives points of Session 19, the simple future and the near future of Session 20, and hearing a routine spoken, which belongs to listening-trainer.
The engine, the styles and the markup are untouched. Only the DECKS data block changes.
Measured: 1 file, 121 insertions, 2 deletions.

### Guides: the verb-trainer workarounds removed from Sessions 8 and 15
Session 8 told the learner to check têm against the conjugation-guide table, because the trainer did not check accents. It does now, so the line says têm has to be typed with its circumflex and points at the table as what to study before a round.
Session 15 told the learner to set the scope chip to All, and warned that ficamos typed for ficámos would not be caught. All is now the default and the form is marked wrong, so both instructions are gone.
Sessions 21 and 22 name the imperative verbs the trainer holds. Both sentences stay true under the opened scope, so neither guide is touched.
Measured: 2 files, 2 insertions, 2 deletions.

### Verb trainer: accents checked, and every verb in scope on arrival
The answer check no longer strips accents before comparing, so tem is no longer accepted for têm, nor falamos for falámos. An answer that is right except for its accents is still marked wrong, and the feedback now names the accents as the thing to look at rather than reading as an ordinary miss.
The scope filter opens on All. The pressed chip on arrival was Sessions 1-3, which hid nine of the twenty-seven verbs until the learner changed it: poder, querer, dizer, saber, dever, ficar, precisar, and the imperative forms of falar and abrir that Sessions 21 and 22 send the learner here to drill.
The chip labels still carry the trainer's own eight-session verb tags rather than the twenty-four session numbering of the course. Re-tagging the verb bank is a separate job, because the guides do not settle a session for about a third of the verbs.
The instructions page no longer promises that accents are forgiven, and no longer describes the bank as holding Sessions 1 through 8.
Measured: 2 files, 17 insertions, 10 deletions.

## 2026-09-11

### Guides: tool descriptions checked against every tool
Sessions 1, 2, 4, 5, 6, 7, 8, 9, 10, 12, 13, 14, 15, 16, 19, 20, 21, 22 and 23: every sentence in the guides that names a tool or says what a tool holds was checked against all 17 tool files, and 32 edits correct the untrue ones. Each tools box now says what a tool holds and, where a taught point has no tool, one sentence says so.
Sends removed where the tool carries nothing for the point: situational-phrases from Sessions 2, 8, 9, 20 and 23; listening-trainer from Sessions 4, 9 and 21; sentence-builder from Sessions 19, 20 and 21; conjugation-guide from Sessions 21 and 22.
Session 7: sentence-builder carries one contraction, so the line no longer says it makes them automatic. Session 12: sentence-builder carries no há, so the line now says it gives general word-order practice.
Session 8: família has no nasal ending, so the pronunciation line names irmão alone. verb-trainer does not check accents, and the line about têm now says so.
Session 15: verb-trainer drills the pretérito perfeito for twelve of this guide's irregular verbs, so the sentence saying no such drill exists is replaced. Session 16: the imperfeito forms are drilled in imperfect-past, not verb-trainer.
Sessions 2 and 9 no longer say their tools drill exactly what the guide teaches. Sessions 4, 10 and 20 no longer say no new tool is needed, since each has a taught point no tool holds.
Measured: 19 files, 37 insertions, 43 deletions.

### Guides: seven false tool claims corrected
Sessions 3, 7, 12, 17 and 18: seven sentences about what a tool drills were untrue, found by checking every tool file. Each tools box now says what a tool holds and, in one sentence, what no tool covers yet.
Session 3: gender-agreement has a Plurals mode that drills words ending in a vowel, -r, -m or -al and all three -ão plurals. No tool yet drills the -z and -s endings, -el, -ol and -ul, or the -il split.
Session 7: the prepositions drill holds the de, em, a and por contractions in its Contractions focus. The send to sentence-builder for num, numa and the com + pronoun set is removed, since it carries none of them.
Session 12: gender-agreement carries none of o quarto, a cozinha or o frigorífico. The line now names casa and mesa, the two nouns from this guide it holds.
Session 17: verb-trainer asks for levantamo-nos and levantámo-nos, so the reflexive nós drop is no longer listed as undrilled. The forward promise of a trainer is removed.
Session 18: listening-trainer and sentence-builder carry no demonstratives, so both sends are removed. The box now links prepositions for the de and em contraction with the article, which this session extends.
Measured: 5 files, 5 insertions, 5 deletions.

### Session 14: tools box linked and corrected
The tools heading now reads "Practice tools for this session", the wording ruled for open question 9. It stays at h2, since the box follows the self-check rather than sitting inside it.
The five tools the box named are now linked: verb-trainer, sentence-builder, situational-phrases, listening-trainer and ser-estar.
Each description is cut to what the tool contains. Seven claims were false: sentence-builder has no é que or fronted prepositions, situational-phrases has no short answers, tu, o senhor or não é? tag, and listening-trainer has no é que.
Added one sentence telling the learner that no tool yet drills the é que pattern, the choice between tu and o senhor, or the não é? tag, and that Part C of the self-check practices them.
Measured: 1 file, 8 insertions, 7 deletions.

## 2026-09-10

### Guides: builder language removed from learner text
Removed build-process text that students could see in ten guides: Sessions 3, 6, 7, 8, 9, 12, 15, 17, 18 and 22.
Where a tools box tells the learner that no tool covers part of the session, that sentence stays. Tool specifications, chat references, the build note pointer and the gap labels are gone.
Session 17: the "Flag: missing tool to build separately" section is removed whole, along with the tools box pointer to it.
Session 9: the promise of a drill tool in the "What to lock in now" card is removed.
Measured: 10 files, 10 insertions, 22 deletions.

### Guides: tools heading placed in the outline
Sessions 5 and 11: the practice-tools label is now an h3 reading "Practice tools for this session", with a .tools-note h3 rule so it sits in the box like the other guides' tools headings.
Sessions 3, 8, 9, 12 and 13: removed the h2 stacked above the tools heading, so the tools h3 now follows "Test yourself", the Session 1 shape. The section labels above the box are unchanged. Session 14 is still held out.

### Guides: tools heading unified
Open question 9 closed by census across all 24 guides: 12 distinct heading variants found, not the 3 on record.
Renamed the practice-tools heading to "Practice tools for this session" in 12 guides. Heading levels unchanged.
Held out: Sessions 5 and 11 have no tools heading, and Session 14 carries the heading with no tool links.

## 2026-09-07 — Session 24: conform and accuracy pass, print script retired

- Converted the single collapsed answer key into eight per-item reveals with sibling
  keys, so the keys print with every reveal closed and no script runs. Verified by
  printing.
- Removed the retired beforeprint script. The guide now carries no script at all.
- Narrowed the 25% per-component claim: reported as widely stated, noted that CAPLE
  does not publish it, and directed the reader to confirm with their exam center.
  Self-check question 1, its key, and the self-scoring sheet updated to match.
- Corrected the official component name to "Compreensão da Leitura e Produção e
  Interação Escritas" and the Reading and Writing time to ~75 min.
- Linked the four practice tools, correcting two folder names that did not exist,
  and replaced a pointer to a flag that was not in the guide with the gap stated
  plainly: no tool runs a full timed mock across all three components.
- Added the cultural note "Depois do exame" on collecting the certificate.
- Brazilian-form pill text to navy, keeping its amber border; focus states on all
  links and reveal toggles; one prose spelling token.

### Session 23: conform and accuracy pass, print script retired
- Seven answer keys moved out of their reveals to sibling `div.key` elements; the retired `beforeprint` script removed.
- Two BR pills dropped from forms that are not Brazilian: `talvez` and `ter que`. The reference column header widened to "Avoid (Brazil) or note", and `ter que` narrowed from nationality to register.
- Cultural note added as Part five, `O dia do exame`: an exam-centre exchange in which every verb addressed to the candidate is third person singular, using three of the guide's own instruction words.
- `.gloss` unscoped from `.ex`, which had left seven of its uses relying on inline styles; the two workarounds removed.
- One pronunciation hint corrected: `shkreh-vah oo-mah men-SAH-zhen` to `shKREH-vah oo-mah men-SAH-zheng`, restoring the stress mark and the final nasal.
- Focus states added at 2px/2px; three practice tools linked, with `ciple-reading-writing` and `ciple-listening` corrected to `reading-writing` and `listening-trainer`.
- Verified by printing.

### Session 22: conform and accuracy pass, print script retired
- Eight answer keys moved out of their reveals to sibling `div.key` elements; the retired `beforeprint` script removed.
- Self-check page break repaired: `page-break-inside: avoid` moved off the single `.quiz-item` wrapper, which is taller than a page, onto each question, so the list flows across the break instead of skipping the rest of the page.
- Six BR pills dropped from forms that are not Brazilian: `o salário`, `o pacote`, `retirar`, `conta`, `Abraço`, `Beijinhos`. Both reference-table column headers widened to "Brazilian contrast or note".
- Cultural note added: the CTT, the Loja do Cidadão and the Junta de Freguesia, with a counter dialogue built entirely from this session's softeners and formal commands.
- Two wrong word counts corrected, both now counting the whole letter: the worked mini-letter is 62 words, the model answer is 30.
- Accuracy repairs: the broken sentence in the escape-hatch card, four `-ão` pronunciation hints given the nasal the guide uses elsewhere, the legend hint aligned with the table, the missing article on the `correio registado` hint.
- Three practice tools linked; a dangling cross-reference to a summary that does not exist removed.
- Checklist A: `.brz` text to navy keeping its amber border, focus states at 2px offset, one prose `grey` to `gray`, the `.gloss` rule reaching the seven glosses outside `.ex`.
- Verified by printing with every reveal closed.

### Session 21: conform and accuracy pass, print script retired

- Ten answer keys moved out of their reveals to become sibling elements, and the retired beforeprint script removed. Verified by printing with every reveal closed.
- Five aria-labeledby attributes repaired to aria-labelledby. The 4 September spelling sweep had shortened them, because the exclusion written for the practice tools was never carried across to the guides. Session 21 was the only guide affected.
- Four BR pills removed from forms that are not Brazilian, and the legend's own worked example replaced with a genuinely Brazilian one. The voce card narrowed from a difference of country to a difference of register.
- New section 04 on the SNS, the numero de utente and the farmacia de servico, the cultural note the Conform Brief assigns to this session by name. Self-check renumbered to 05.
- Amber text recolored, focus states added, and the six practice tools linked. The tools note had named ciple-listening, a folder that does not exist; corrected to listening-trainer.
- Pronunciation hints for tenha and venha given back their nasal vowel.

### Session 20: conform and accuracy pass, print script retired

- The answer key moved out of its reveal to become a sibling `div.key`. The print
  selectors name `div.key` and outrank the screen rule. The retired `beforeprint`
  script was removed, the ninth guide to carry it. Verified by printing with the
  reveal closed.
- Five BR pills removed from forms that are not Brazilian: `vou a comer`,
  `vou a comprar pão`, `talvez`, `na próxima semana` and `ter que`. The legend's own
  example was one of them and now shows `planejar`. `ter que` is recorded as a
  register point rather than an error.
- Section 3 narrowed. The simple future is the written and formal register, kept
  alive in careful speech in Portugal more than in Brazil.
- The `amanhã` pronunciation hint was wrong in four places, stressing the middle
  syllable and dropping the nasal the guide gives every other one. Now `ah-mah-NYANG`.
- New section 8, `Fica combinado`, on how a plan is proposed, hedged and closed in
  Portugal, with every plan carried by one of the session's three future forms.
  `combinar` added to the plan and intention vocabulary.
- BR pill text to navy keeping its amber border, focus states at 2px/2px, one prose
  `grey` to `gray`, and six tool links added in the bare directory form.

### Session 19: conform and accuracy pass, print script retired

- Answer keys moved out of their reveals to become siblings, so all ten print with every reveal closed. Verified by printing.
- The retired beforeprint script removed. The guide now runs no script.
- Amber taken off text. The BR pill is navy and keeps its amber dashed border, and the wrong-form cross is muted. Amber stays on borders, rules and swatches.
- Focus states added, a 2px outline at 2px offset on links and reveal toggles.
- gender-agreement and sentence-builder linked from the tools note. A sentence pointing at a build note that does not exist was rewritten.
- preferir X a Y folded in as a card, three worked examples and a new self-check question, closing the content gap the conform brief assigns to this session.
- Cultural note added as section 8, o Porto contra Lisboa. Every comparison in it is a structure this session teaches.
- Accuracy: three -issimo pronunciation hints were each missing a syllable, two sample word counts were wrong, and one subject-verb disagreement was corrected.

### Session 18 — conform and accuracy pass, print script retired

- The eight answer keys move out of their reveals to become sibling `div.key` elements, so every key prints with the reveals closed. The retired `beforeprint` script is removed.
- Focus states added to links and reveal toggles, a 2px outline at 2px offset.
- The BR pill on `isto aqui` is dropped. Reinforcing a demonstrative with its anchor adverb is ordinary European Portuguese, as section 1 already teaches.
- The over-correction note now records `antes do filme começar` as widely used in Portugal while keeping the separated form as what the CIPLE expects.
- The pronunciation hint for `àquelas` corrected to `ah-KEH-lash`, which had duplicated the masculine plural.
- The pronoun example changed to `gosto de ti`, since `a seguir a si` used neither of the prepositions the rule is about.
- New section 7, a cultural note on how directions are given in Portugal.
- `listening-trainer` and `sentence-builder` linked in the bare directory form. The missing demonstratives drill is recorded for a tool chat.
- `.brz` moves from amber to navy under ruling 3a. The BR label carries the meaning, so no color does it alone.
- Two prose `grey` to `gray`.
- Verified by printing with every reveal closed.

### Session 17 — object pronouns and enclitic placement

Conform and accuracy pass. The ten answer keys moved out of their reveals to become sibling `div.key` elements, and the retired `beforeprint` script was removed. Five BR pills that marked forms which are not Brazilian (`vejo-te`, `faz-o`, `não dar-lhe-ei` twice, `levantamos-nos`) lost the pill, since the legend reserves that tag for Brazilian forms. Section 5's claim that the fused forms are alive in everyday speech was narrowed to the `me`, `te` and `lhe` forms, which is what its own note defends. New section 11, a cultural note on counter language, with every clitic in the Portuguese paragraph enclitic. The `.brz` text color moved from amber to navy and kept its amber border. Focus states added at 2px offset. Two tool names became links. One prose `grey` became `gray`. Verified by printing with every reveal closed.

### Session 16 — conform and accuracy pass, print script retired

- Answer key split into four per-item reveals, each with a sibling `div.key`. Print selectors carry `.quiz-item` so every key prints with the reveals closed. Verified by printing.
- Retired `beforeprint` script removed. No script remains in the guide.
- Focus states added, 2px outline at 2px offset, on links and reveal toggles.
- `.brz` text moved from amber to navy under ruling 3a. The amber border is kept.
- Two prose `grey` to `gray`. The `.sw-grey` class is unchanged.
- `verb-trainer` and `imperfect-past` linked in the bare directory form.
- New section 8, a cultural note on `Era uma vez` and the storytelling register, written entirely in the imperfeito.
- Accuracy: the `enquanto` gloss corrected to a progressive, the `queria` pronunciation hint corrected, the `quis` gloss softened, and `não quis` added to the `querer` row.

### Session 15 — conform and accuracy pass
Answer keys became siblings of their reveals and the retired print script was removed. Corrected two false claims about the regular endings: the accented nós form belongs to -ar verbs in Portugal, and the -er and -ir nós forms are the ones identical in both tenses. Replaced a descriptive houve example with an eventive one and signposted the imperfeito. Added a cultural note on the Santos Populares and São João no Porto, a note on the vimos and viemos overlap, focus states, links to verb-trainer and conjugation-guide, and amber text moved off text per ruling 3a. Verified by printing.

### Session 14: conform and accuracy pass, print script retired

- Answer key moved out of its reveal to become a sibling `div.key`, so all
  eighteen answers print with the reveal closed and no script runs. Verified by
  printing.
- Retired `beforeprint` script removed. The guide now carries no scripts.
- Ruling 7: the four top-level `.ref-section` wrappers became `section`, so they
  carry the same margin as their sibling sections. Their comments, which asserted
  the opposite, were rewritten.
- Ruling 3a: two amber text colors moved to teal; the BR pill takes navy text and
  keeps its amber border. All four amber border uses are unchanged.
- Focus states added at 2px outline and 2px offset. There were none.
- Accuracy: the double-negative card corrected from *Não como nunca carne* to
  *Não como carne nunca*, agreeing with the guide's own note on nunca. The porque
  section rewritten so that *por que* is shown as Brazilian rather than as a formal
  European variant; Portugal writes the leading question why as one word in every
  register. The Quantos row of the question-word table given the é que form its
  own column header promises. A cross-reference to Part 3 corrected to Part 4.
- Spelling: two prose grey tokens became gray. The `.sw-grey` class stays as
  repository vocabulary.

### Session 13: conform and accuracy pass, print script retired

- The single collapsed answer key became 13 per-item reveals. Each answer moved out of its reveal to become the next sibling in a `div.key`, so every answer prints with all reveals closed. The retired `beforeprint` script came out inside this same change and never before it, because it was the only thing making answers print.
- Both print selectors are led by `section` and name `div.key`, so they outrank the screen rule that hides the key.
- Focus states added at a 2px outline and 2px offset on links and reveal summaries, where the guide carried none.
- Amber removed from text under ruling 3a: the `.brz` pill takes navy text and keeps its amber border, which is the legend exception, and the callout label takes teal.
- New cultural note covering the Lisboa and Porto metro line naming, Comboios de Portugal and its classes of service, and azulejo street name tiles.
- The two practice tools named in the guide are now links rather than bare code spans, in the same `../tools/<name>/` form Session 12 uses.
- Accuracy: `o ónibus` takes the circumflex in all four places, matching `o metrô` in the same table and the flashcards tool. The post office becomes `os correios` in five places, with the singular kept in the vocabulary row as the word for the mail. The pronunciation hint for `Atravesse a rua` had no basis and is corrected. `o bilhete` drops its final vowel to match the flashcards tool. The closing thanks now gives both `obrigado` and `obrigada`.
- Prose `grey` became `gray`. The `.sw-grey` class name and the guide's `ah` convention for the article `a` are repository vocabulary and travel to the shared stylesheet job rather than being changed in one guide.

### Sessions 13 to 24: CSS variable --grey renamed to --muted

- Ruling 4 option A applied ahead of the per-session conform passes: eleven guides renamed the CSS variable `--grey` to `--muted`, 91 lines, value `#4A5A66` unchanged throughout.
- Sessions 13, 15, 16, 17, 18, 19, 20, 21, 22, 23 and 24. Sessions 1 to 12 and 14 already used `--muted` and were not touched.
- Measured before the run: all eleven carried `--muted` zero times, so no guide defined both names and no declaration could be merged. Measured after: zero `--grey` remains anywhere in `sessions/`, and every one of the 24 guides carries exactly one `--muted:` declaration.
- Names only. The `--muted` value collision across surfaces is not resolved here and belongs to the shared stylesheet job.
- This does not touch prose `grey`, the `.sw-grey` identifier, or any `grey` gloss, none of which the pattern can reach. Those are handled inside each guide's own conform commit.

### Session 12: conform and accuracy pass

- Answer key converted to nine per-item reveals, each answer a sibling of its reveal so it prints with every reveal closed. The retired beforeprint script removed.
- Cultural note added on Portuguese floor numbering (rés-do-chão, r/c), with a CIPLE line on describing where you live.
- Amber removed from text under ruling 3a: section and question numbers are now teal, and the BR pill text is navy with its amber border kept.
- Focus states added to links and reveals, a 2px outline at 2px offset.
- Tool names linked to prepositions, sentence-builder and gender-agreement.
- Accuracy: em frente a described as less usual in Portugal rather than Brazilian; ha versus tem taught as a stated subject rather than a named owner; the nasal pronunciation hints made consistent.
- Verified by printing with every reveal closed.

### Session 11: conform and accuracy pass

- Checklist A item 4 and item 13: the single collapsed self-check becomes ten per-item reveals, each answer moved out of its reveal to become a `div.key` sibling. The retired `beforeprint` script is removed and the guide now runs no script at all.
- Checklist A item 10: fourteen `--grey` tokens become `--muted`, value `#4A5A66` unchanged, leaving exactly one `--muted:` declaration. Ruling 4 option A.
- Checklist A item 11: five declarations putting amber on text become teal `#006060`. The `.brz` pill takes navy `#0F1C2E` under the ruling 3a legend exception, keeping its amber dashed border and its BR prefix. The `.card.amber .label` rule was deleted rather than recolored, since teal is already the inherited value.
- Checklist A item 5: the section label and heading take the settled Sessions 1 and 3 pair, `Self-check` over `Test yourself`.
- Checklist A item 6: a cultural note added on the mercado municipal, the sales seasons and Multibanco, in simple European Portuguese with an English gloss.
- Checklist A item 2: the shared stylesheet does not exist yet, so the link is deferred.
- Checklist C item 1: the clothing size letters `P, M, G` were the Brazilian system presented as Portuguese. Portugal labels `XS` through `XL` alongside the European numbers. The Brazilian letters move to a contrast card. The claim that `se faz favor` is more common than `por favor` in service was softened to what a source supports.
- Checklist C item 3: the CIPLE writing sample said `não calço o número certo` under an English gloss reading "they did not have my size." It now reads `não tinham o meu número`, which fixes the meaning and the tense together. The sample is 30 words, not the 31 claimed.
- Checklist C item 5: all four tool links resolve, and the three forward promises to Sessions 14, 15 and 18 match those sessions.
- Recorded, not acted on: `tools/flashcards/index.html` carries none of this session's vocabulary, so checklist C item 4 passed with nothing to compare. That belongs to a Tool chat.
- Verified: 44134 bytes against 43048, 659 lines unchanged, ten reveals and ten sibling keys, zero scripts, zero `--grey` tokens, three amber uses remaining and all three structural.

### Sessions 1 and 2: nested reference wrappers become div

- `sessions/a1-session-01-sounds-alphabet-greetings.html` and `sessions/a1-session-02-pronouns-ser-estar-nationalities.html`: the nested `.ref-section` wrapper in each guide changes from `section` to `div`, two lines per file.
- A nested `section` inherits the bare `section` selector, which carries `margin-top` and nothing else: 52px on screen and 24px in print in Session 1, 42px and 20px in Session 2. The reference block therefore sat lower than its neighbors on screen. The border and padding live on `h2` and `.sec-head`, and neither wrapper contains either element.
- Print is unaffected. `.ref-section` occurs 25 times in the repository, 24 rules and one comment, and every rule is `page-break-before: always;` and nothing else, so the class has no screen rule anywhere and changing the element name disturbs nothing.
- Sessions 9 and 18 already used `div` deliberately and were not touched. Session 14 carries the opposite defect, four top-level `div` wrappers missing the section styling their neighbors have, and those become `section` inside Session 14's own conform commit.
- Verified: two changed lines per file, line counts unchanged, 8 bytes off each file at 4 bytes per tag. Session 1 is 41394 bytes against 41402, Session 2 is 40676 against 40684. A screen check confirmed the Session 1 reference heading now sits at ordinary spacing.
- Committed as `6c28e66`; this entry follows in a separate commit.

### Reference blocks — nested wrappers

Sessions 1 and 2 each carried a `.ref-section` wrapper nested inside a parent
section, which picked up the bare section rule's top margin and pushed the
reference heading below its normal position on screen. Both wrappers become
`div`, matching Sessions 9 and 18, which were authored that way deliberately.
The `.ref-section` pattern is print-only in all 24 guides, so print is
unchanged. Session 14's four top-level wrappers carry the opposite defect and
are handled inside that guide's own conform commit.

## 2026-09-06

### Guides: teal variable rename and gloss scope promotion
- Renamed `--teal-deep` to `--teal` in Sessions 12 and 13. Both named `#006060`, which the other 22 guides already call `--teal`. Value-neutral, 50 tokens.
- Promoted `.ex .gloss` to a bare `.gloss` rule in Sessions 11, 18, 19 and 20, so the gloss identity declarations apply to every gloss rather than only those inside an example block.
- Removed one inline `style` workaround on a gloss element in Session 20, now redundant.
- Session 22 left unchanged: its `.ex .gloss` declares `display: block` only, which is contextual layout rather than scoped identity.

### Landing page: checklist D
- First pass on `index.html` since the initial build.
- Focus: added the note-block link, which had no focus style, and set the outline to 2px to match the guides.
- Hover: session rows and tool cards now border in `--teal` at 6.61:1, replacing `--teal-bright` at 2.30:1, which was below the 3:1 interface threshold and was the only hover signal on the session rows.
- `--muted` unified to `#4A5A66`, the value settled repository-wide in `0a90d85`.
- Removed two unused custom properties, `--amber` and `--radius`.
- Promoted three inline link colors to a `.note a, footer a` rule.
- Shared stylesheet: deferred, it does not exist yet.
- Verified: all 43 on-disk links resolve, and every color in the palette was measured for contrast.
### Tools: ruling 3a carried to the tools
- Amber never colors text. 52 declarations across 16 files became teal #006060 (28) or navy #0F1C2E (24).
- Navy where teal already carries a meaning in that file: wrong-answer states whose correct twin is teal or green, ser against estar, imperfeito against preterito, speaker A against speaker B, the low timer against the normal one, and the Brazilian markers .brz and .br-note.
- Eight of the 52 shared a line with a structural amber use and kept their borders and backgrounds. 24 uses of var(--amber) survive untouched.
- The figure was 43 in the brief. Nine more colored text through --estar, --warn and --bad, which resolve to the same failing value.
- No value changed. Both #B4640A and #C85200 fail the 4.5:1 text threshold on the light surface every tool has.

### Convention: ah for the article a in pronunciation hints
Settled as ah on the measured majority: Session 13 alone writes it sixteen times and no guide writes uh for the article.
Thirteen strings swept: seven in tools/flashcards, five in tools/situational-phrases, one in Session 07, which wrote ah FREN-tuh duh and uh PEH on consecutive rows.
Covers the preposition and the estar a construction as well as the article, which is what Session 13 already does with à direita.
Anchored on whole pronunciation strings. The unstressed final -a inside a word stays uh, as in ROH-puh and KON-tuh.
Step 5, item 5. This closes step 5.
### Guides: print spacing repair and Session 11 consistency
Session 04: .check wrapped all ten self-check items and carried page-break-inside:avoid, so a block taller than a page made Chrome abandon the rest of the current page. The avoid stays on .check li.
Session 09: the same shape, with each .quiz-item a Part holding up to three question-and-answer pairs.
Session 08: no wrapper bound a question to its answer at all. The pair is now bound on details.answer and .ans themselves.
Sessions 04 and 08 also carried .quiz-item in a print rule and contain none. The inert selector is removed.
Print containers no longer carry page-break-inside:avoid. The avoid stays on rows, legends, single-question wrappers and the question-and-answer pair, with orphans and widows guarding the containers that now break. Sessions 08, 09 and 13.
Reference tables no longer force a fresh page. page-break-before:always cost a part-blank page before each one, three or four per guide. Sessions 04, 08, 09 and 13.
Session 11: four tool links to the bare directory form, focus states from 3px to 2px.
Verified by printing.

### Tools: settle --muted at #4A5A66
Six tool files moved to a single value: five from #6C7782 and verb-trainer/index.html from #7A8794.
Accessibility repair rather than a consistency tidy. Every tool body is light, and both retired values fell under the 4.5:1 body-text threshold across 68 of 69 uses, which are color declarations.
Step 5, item 3.

### Tools: grey variable rename

- Retired `--grey` in favor of `--muted`, per ruling 4. Completes the rename begun in the guides at `b0ad3fb`.
- 66 tokens across 7 tool files. Scoped to `tools/` so that `CHANGELOG.md`, which records the rename, is not itself rewritten.
- No declaration merged: no file defined both names, verified before the run.
- Four values now sit behind `--muted` by design. The single value decision is the next step 5 item.

### Tools: teal variable rename

- Retired `--bright` and `--bright-teal` in favor of `--teal-bright`, per ruling 4 option A.
- 80 tokens across 9 tool files. Value-neutral: all 16 definitions carried `#00B4B4` before and after.
- No guide and no landing page token was touched; both measured at zero before the run.
- Corrected the brief's count of 18 definitions in 18 files to the measured 16 in 16.

## 2026-09-04

### Practice tools: British spellings to American

- Seventeen tokens across seven tools: `prepositions`, `ser-estar`, `conjugation-guide`, `gender-agreement`, `speaking-practice-pack`, `listening-exam`, and `verb-trainer/instructions.html`.
- Six `practise`, three `memoris-` forms, three colour-family, one `favourite`, one `centre`, two `apologise`, one `labelled`. All prose or visible button labels; no identifiers, anchors or storage keys.
- Word-boundary matching only. Six `aria-labelledby` attributes in other tools were left untouched, as were 66 `--grey` CSS variable uses and the `pt_s11_shopping_clothing_colours_v2` storage key.
- Verified: the at-risk word count was unchanged before and after apart from `entre`, which fell by one because `centre` contains it and `center` does not.
- This entry closes the British spelling pass across `tools/`.

### Shopping tool: British spellings to American

- `tools/shopping-clothing-colors/index.html`: 18 edits on 17 lines. Fifteen colour-family tokens, one `recognise`, and two `grey` losses beside *cinzento*.
- Seven of the eighteen are identifiers: `data-panel`, `id`, `renderColour` and `chooseColour`. The `#colour` anchor was measured unreferenced repository-wide before the rename.
- Left unchanged: the localStorage key `pt_s11_shopping_clothing_colours_v2`, which a rename would wipe; twelve `--grey` CSS variable uses, which belong to the shared stylesheet job; and twelve `dialogue` tokens, all of which mean a conversation and are already correct American spelling.
- Verified: 33435 bytes against 33450, a drop of exactly 15, one per colour-family token; 566 lines unchanged; at-risk word count 9 before and 9 after. Color agreement tab confirmed rendering after the rename. Committed as `8ab4e37`; this entry follows in a separate commit.

### Session 11 spelling

British spellings replaced with American across Session 11: 21 colour tokens
(including the .colorgrid class and the section anchor), 5 -ise forms, and 5
uses of grey in teaching text. The --grey CSS variable was deliberately left
in place for the shared stylesheet job. The tool link label on the practice
line now matches the shopping-clothing-colors folder it points at.

### Reference tables start their own printed page

Carried in six blocks across 23 guides. Session 3 is the source of the pattern and
is unchanged.

- The forced page break moved off the reference table and onto a section wrapping
  the whole reference unit: the heading, its introduction, the hint and the table.
  The old rule broke the page after the heading and introduction, stranding them at
  the foot of the previous page, leaving most of that page blank, and still spilling
  a row of the table overleaf.
- `page-break-inside: avoid` was dropped rather than carried over. The table is now
  allowed to split across pages, and the header row repeats after the break.
- Where a guide had no element to wrap, one was inserted around the reference unit:
  a `section`, or a `div` where the guide styles the bare `section` element.
- In Sessions 01, 02, 09, 14 and 18 an inserted wrapper nests inside an existing
  styled section and picks up that guide's own section spacing, which shifts screen
  margins a little. Session 09 also picks up padding and a border below. Print is
  unaffected in every case. Whether to override that spacing is still open.
- The old `.ref-table` print rule was replaced in every guide, never left standing
  beside the new one, and no `.ref-table` CSS rule survives anywhere in the
  repository. The `ref-table` classes on the wrappers and the tables were left alone.
- The `.ref-hint` print rule is unchanged in every guide.
- Verified per guide: section, div and table tags balance as they did before, the
  `ref-section` class count equals the number of reference units, the residual
  `ref-table` class count is unchanged, and a full diff shows no line moved that was
  not meant to move.
- Six standing rulings were made over the campaign and are recorded in its closing
  record. They cover the choice of wrapper element, where a wrapper starts when the
  unit has no heading, the one guide that places its hint below the table, and the
  one guide that carries no hint element at all.

## 2026-09-01

### Spelling and print separation
- Session 3: neighbour becomes neighbor. The word is already on ruling 2's first table and survived the conform pass.
- Session 5: behaviour becomes behavior, in a CSS comment added by the sibling-answer conversion. The word is on neither ruling 2 table and revision 19 owes it an entry.
- Session 3: the printed answer keys gain a top rule and a little space. The reveal that separated key from question on screen is hidden in print, so the answer list previously ran straight on from the question list. No markup changed and no question text is repeated.

### Session 5
- Answer keys become siblings of their reveals; the beforeprint script is retired. The data-q "question then answer" print rebuild is unchanged and now renders, because no closed reveal can hide the key.

### 2026-08-31 — Session 3

Answer keys become siblings of their reveals, print script retired.

The five answer lists for Parts A through E moved out of their reveals and now sit as
the next sibling of each one. Print hides the reveal and shows the key directly, so
every answer reaches paper whether or not the reader opened it, and no script runs
during printing.

On screen the reveal supplies the top of the card and the key the bottom, so the
bordered box reads exactly as it did before.

The beforeprint script added under checklist A item 13 is removed, since the
mechanism it worked around is gone.

### 2026-08-31 — Session 6

Answer keys become siblings of their reveals, print script retired.

The ten answer keys moved out of their reveals and now sit as the next sibling of
each one. Print hides the reveal and shows the key directly, so every answer reaches
paper whether or not the reader opened it, and no script runs during printing. The
guide's own appearance is unchanged on screen and on paper.

The `beforeprint` script added under checklist A item 13 is removed, since the
mechanism it worked around is gone.

## 2026-08-31

### Session 7 — prepositions and the contractions

- The answer keys now sit outside their reveals, as siblings. The print
  stylesheet shows them directly, so nothing is added to the document after the
  browser has counted its sheets. Verified by printing: eleven answers visible
  on paper, the tools note and the document footer.
- The print block now hides the reveal outright rather than hiding its summary.
  The question sits outside the reveal, so the reveal would otherwise have
  printed as an empty bordered strip above every answer. The answer now carries
  the border, the full radius and the teal left edge.
- The key's former top margin became its own top padding, which renders the same
  inside a transparent bordered box and keeps the gap under the label unchanged.
- The print script is retired and the noscript notice is removed, since the keys
  no longer depend on scripting to print.
- Screen appearance is unchanged.

### Session 4 — numbers, days, months, dates, telling time

- The answer keys now sit outside their reveals, as siblings. The print
  stylesheet shows them directly, so nothing is added to the document after the
  browser has counted its sheets. Verified by printing: ten answers visible on
  paper, the tools section and the document footer.
- The print block now hides the reveal outright rather than styling it. The
  question sits in the list item above, so the reveal carries nothing on paper.
- The print selectors carry the .check li prefix and name div.key, because the
  screen rule that hides the key is more specific than a bare
  details.answer + .key and would otherwise win, printing every unopened answer
  blank.
- A print rule giving the reveal a solid top border is removed. It never
  rendered, having been outranked by .check li details.answer, which sets
  border-top to none.
- The print script is retired.
- Screen appearance is unchanged.

### Session 2 — subject pronouns, ser and estar, countries and nationalities

- The answer keys now sit outside their reveals, as siblings. The print
  stylesheet shows them directly, so nothing is added to the document after the
  browser has counted its sheets. Verified by printing: nine answers visible on
  paper, the tools section and the document footer.
- The print block now hides the reveal outright rather than styling it. The
  question sits outside the reveal, so the reveal would otherwise have printed
  as an empty bordered strip above every answer. The answer now carries the
  border and the teal left edge.
- The horizontal padding moved onto the answer, which the reveal used to supply.
- The print script is retired.
- Screen appearance is unchanged.

## 2026-08-30

### Session 1 — sounds, alphabet, greetings

- The answer keys now sit outside their reveals, as siblings. The print
  stylesheet shows them directly, so nothing is added to the document after the
  browser has counted its sheets. Verified by printing: ten answers visible on
  paper, the tools section and the document footer.
- The print block now hides the reveal outright rather than styling it. This
  guide's summary carries no text, so the reveal would otherwise have printed as
  an empty bordered strip above every answer. The answer carries the border.
- The print script is retired. The ruling 3 label toggle is unchanged.
- Screen appearance is unchanged. The horizontal padding was already on the
  answer, so nothing moved.

## 2026-08-29

### Session 10 — food, meals, cafe and restaurant, quantities

- The answer keys now sit outside their reveals, as siblings. The print
  stylesheet shows them directly, so nothing is added to the document after the
  browser has counted its sheets. Verified by printing: eleven answers visible
  on paper, the tools section and the document footer.
- The reveal label now switches between Answer and Hide, per ruling 3. Open and
  closed previously differed only by the label's border color, which ruling 3
  bars. The function is the one already in use on Sessions 8 and 9.
- The print script is retired.
- The noscript printing notice is removed, because the keys now print with
  scripting turned off.

### Session 9 — daily routine, reflexive verbs, frequency adverbs

- The answer keys now sit outside their reveals, as siblings. The print
  stylesheet shows them directly, so nothing is added to the document after the
  browser has counted its sheets. Verified by printing: twelve answers visible
  on paper, all six parts, the tools section and the document footer.
- The horizontal padding moved onto the answer, which the reveal used to supply.
- The print script is retired. The ruling 3 label toggle is unchanged.
- The noscript printing notice is removed, because the keys now print with
  scripting turned off.

### Session 8 — family and physical description

- The answer keys now sit outside their reveals, as siblings. The print
  stylesheet shows them directly, so nothing is added to the document after the
  browser has counted its sheets. This fixes the print truncation that cut the
  practice tools section and the document footer from paper.
- The print script is retired. The ruling 3 label toggle is unchanged.
- The noscript printing notice is removed, because the keys now print with
  scripting turned off.

## 2026-08-28


- Running footer switched off in print across all 24 guides. Checklist A item 14
  prescribed a bottom @page margin, and that mechanism does not act: a
  position:fixed footer anchors to the page area, which is what an @page margin
  shrinks, so the margin moves the footer and the text down together. A negative
  offset measured worse. Measured across all 24 guides before any edit, 23 of
  which carried the rule; the entry below naming only Sessions 4 and 9 predates
  that measurement. All 24 now carry one identical comment recording the
  decision, and the print-footer div stays in the markup. Sessions 8 and 24 also
  hid the document footer in print, and both had that suppression removed.
  Session 1 carried a 4mm bottom offset, the only nonzero value. The 18mm
  reserved margin is unchanged. A loose printed page from the middle of a guide
  no longer names its session; restoring a repeating footer needs a tfoot
  mechanism and belongs to the shared stylesheet job.

- Session 10 conformed to house style. Spelling, CSS variable names, amber removed
  from all text per ruling 3a, focus states, per-item answer reveals, tool links,
  and a cultural note on the bica, the cimbalino, the counter and the pastelaria.
- Session 10 content pass. Moved a Portugal-internal regional variant out of the
  Brazilian-contrast column, corrected a gloss implying presunto means the same in
  both countries, marked an incorrect verb form with the wrong-form class, and
  rebuilt a model answer labelled 29 words that was 23, below the range its own
  task set.
- Running footer switched off in print on Session 10. A position:fixed footer
  anchors to the page area, which is what an @page margin shrinks, so the margin
  moves the footer and the text down together. Measured with the full 18mm
  reserved, and a negative offset measured worse. Sessions 4 and 9 carry the same
  rule and the same defect.

- Session 9 conformed to house style. Spelling, CSS variable names, amber removed
  from all text per ruling 3a, focus states, per-item answer reveals, tool links,
  and a cultural note on Portuguese meal times.
- Session 9 content pass. Corrected a rule claiming every frequency adverb moves
  the reflexive pronoun in front of the verb, which the guide's own worked example
  contradicted. Replaced a trigger example that carried Brazilian word order.
- Adopted Session 2's wrong-form class for incorrect Portuguese forms, which had
  been marked with the class the legend reserves for correct ones.
- Noted in CEFR-ALIGNMENT that session 9 introduces pronoun placement and session
  17 covers it in full, matching how sessions 2, 4 and 6 already point forward.

### Flashcards tool conformed
- The four decks were chipped by the retired class numbering. They now carry the
  24-session numbering: clothing and shopping is Session 11, post and finances is
  Session 22, and the old routine deck is split into Session 9 for the frequency
  adverbs and Session 13 for transport, because one chip cannot name two sessions.
- The weather deck takes a Weather chip rather than a number. No session teaches
  weather, and a line under the chips now says so.
- Corrected the note on ter de, which said ter que is not European. The Session 6
  conform had already settled that ter que is common in Portugal.
- Accessibility: the category label and the Still learning label were amber on a
  light surface, at 4.02:1 and 4.40:1. They are now teal and navy, and amber keeps
  the button border. The muted grey behind seven pieces of reading text measured
  3.29:1 and moves to the value the guides use.
- Keyboard focus now reaches every control, and the flip card is a real button, so
  a card can be flipped without a mouse for the first time.
- A selected chip now carries a check mark as well as a fill color.
- The End button, the chips and the two checkboxes now meet the 44 pixel target.
- No card was added, removed or rewritten. The deck rebuild is a separate job.

### Session 8 conformed
- Family and physical description brought to house style under checklists A and C.
- Corrected a self-contradiction on tem and tem with a circumflex. The table gave a
  two-syllable pronunciation hint while the card beside it said the two sound almost
  the same. Both now say the same thing, which is the wording Session 6 already uses.
- Moved louro out of the Brazil note column. It is a Portugal spelling variant, and
  the column said the opposite.
- The six practice tools named in the guide are now links. All six exist.
- Accessibility: the amber card tag and question numbers are now teal, and the
  Brazilian-form pills are navy, where teal would have contradicted the legend. Amber
  keeps every border and the dashed swatch. Keyboard focus now reaches every link and
  every reveal. The answer reveal also changes its label from Answer to Hide, so its
  open and closed states are not told apart by color alone.
- Added a noscript line telling a reader with scripting off to open the keys before
  printing.
- Added a cultural note on puxar a, the everyday way of saying who a child takes after.
- CEFR-ALIGNMENT.md now records that Session 8 also gives age with ter plus anos and
  the estar com plus noun pattern for passing physical states.

### Session 7 CEFR row amended
- The Session 7 row now records the fused com plus pronoun forms, comigo through
  convosco, which the guide teaches and the row did not name. Held from the Session 7
  conform pass and made as its own commit.


### Session 7 conformed
- Prepositions and the contractions brought to house style under checklists A and C.
- Replaced one Brazilian form in a worked example and corrected the tagging of `pra`.
- Removed a forward reference to a session the toolkit does not have.
- The self-check now reveals answers one item at a time.
- The answer key now prints. This was measured by printing, not by reading CSS.

### Answer keys now print in every guide
- The self-check answer keys are collapsed reveals. Printed with the keys closed,
  they came out blank in every guide, because a closed reveal cannot be opened by
  CSS in any browser: `open` is an attribute, not a style.
- Every guide now carries a short script that opens the reveals when a print
  begins and restores the reader's own open and closed state afterward.
- Dead CSS declarations that appeared to handle this, and did not, were removed.
- Session 8 needed a different fix: its question text sits inside the reveal
  summary alongside the toggle label, so the print rule now hides only the label
  and the question prints.
- Verified by printing Sessions 1, 2, 4, 5, 6 and 8, covering all three
  mechanisms. The defect had previously been recorded as fixed on the strength of
  reading the CSS.

## 2026-08-24 — Session 6
- Conformed Session 6 to house style: American spelling in four places, and the
  three practice tools named in the guide are now links.
- Split the single answer key into ten per-item reveals, matching the pattern
  already used in Sessions 1, 4, 5, 8, 15, 17, 18 and 19.
- Removed the BR tag from ter que. The guide's own text says ter que is common in
  Portugal and not an error, while the tag marked it as a Brazilian form not to
  use, so the card contradicted itself. ter de remains the recommended default.
- Corrected the pronunciation of têm. The table gave it a two-syllable hint while
  the card beside it said the singular and plural sound the same. Both now say
  the same thing: they are very close, the plural is a little longer in careful
  speech, and the difference really lives in writing.
- Softened the claim that saudade is a uniquely Portuguese word. It is a
  Portuguese word, used across the language, and the point being made is that it
  has no single English equivalent.
- Corrected the self-check sample answer, labeled 29 words when it is 25.
- Added a cultural note on saudade in everyday Portuguese speech.
- Accessibility: the amber card labels are now teal, and the Brazilian-form pills
  are navy, where teal would have contradicted the legend. Amber keeps the pill
  border, the card edge and the dashed swatch. Keyboard focus now reaches every
  link and every reveal.
- The answer key now prints in full whether or not the reader opened it. Printed
  on 25 August with the key closed, the ten questions appeared and every answer
  was missing. No CSS rule can open a closed reveal, so the guide now carries a
  short script that opens them for printing. One dead declaration removed.
- Renamed the future possessives tool from possessive-trainer to possessives,
  matching the slug the conform brief already fixes for it.
- Normalized the CSS variable names to the house set: --teal-deep is now --teal
  and --grey is now --muted.
- CEFR-ALIGNMENT.md now records that Session 6 also gives the near future with
  ir plus infinitive, with Session 20 covering it in full.

## 2026-08-24 — Session 5
- Conformed Session 5 to house style: American spelling in three places.
- Corrected the advice on addressing a stranger. The guide recommended você as
  the safer, more polite choice. In Portugal o senhor and a senhora are the safe
  choice, and você is heard by some speakers as cold or too direct, so the
  guidance now says so.
- Added a cultural note on how people are addressed in Portugal, where the
  pronoun is often dropped entirely in favor of a name, a title, or the bare
  third-person verb.
- Accessibility: amber colored text in three places. The verb-table ending column
  is now teal, since the endings are Portuguese forms to learn and teal is what
  teal means in this guide. The amber card labels are teal. The Brazilian-form
  pills are navy, where teal would have contradicted the legend. Amber keeps the
  pill border, the card edge and the dashed swatch.
- Keyboard focus now reaches the four tool links, the two external links and the
  fifteen answer reveals, none of which had a focus style.
- Normalized the CSS variable names to the house set: --grey is now --muted.
- The fifteen answer reveals now print in full whether or not the reader opened
  them. Printed on 25 August with them closed, the guide produced fifteen empty
  boxes: the question sits inside the reveal summary, so hiding the summary lost
  the question as well as the answer. No CSS rule can open a closed reveal, so
  the guide now carries a short script that opens them for printing. Its own
  data-q print design was already correct and had simply never rendered, and it
  now prints each item as question then answer on one line.
- CEFR-ALIGNMENT.md now records that Session 5 also introduces negation and
  yes/no questions, with Session 14 reviewing them.

## 2026-08-24 — Correction to the palette claim in the entry below
- The correction dated 24 August states that the verb trainer and its instructions
  page share a palette variant used nowhere else in this repository. That is not
  true and is withdrawn. Seven files carry --ink #1B2733 and --line #DBD3C4: the
  conjugation guide, flashcards, prepositions, pronunciation, ser-estar, the verb
  trainer, and the verb trainer's instructions page.
- Those values are the earlier house palette for the tools, against #14202E and
  #DCD6C7 in the study guides. The tools differing from the guides is a house-style
  matter for the tool pass, not evidence that anything came from elsewhere.
- The conclusion of that correction is unchanged. Every HTML file in this repository
  was written for this project. What settled it was the owner's own account of how
  the material was built, not the palette.
- Both earlier entries stay as written. This project corrects the record forward
  rather than editing what was already published.

## 2026-08-24 — Session 4
- Conformed Session 4 to house style: American spelling in seven places, and the
  three practice tools named in the guide are now links.
- Split the single answer key into ten per-item reveals, matching the pattern
  already used in Sessions 1, 5, 8, 15, 17, 18 and 19.
- Removed a claim that nothing in the guide was left unverified, which
  CONTRIBUTORS.md contradicts. It sat in the tools note rather than the footer,
  where the same claim was found in Sessions 1 and 2.
- Removed an unsourced claim that the choice between menos and para for telling
  the time is regional, north against south. Both forms are correct and both are
  kept; only the geographic claim is gone.
- Removed a claim that Portuguese speakers sometimes join a pair of digits when
  reading a phone number, which the guide gave no example of.
- Added a cultural note on how dates are written in Portugal and on the national
  and municipal feriados.
- Accessibility: amber colored text in four places and is now teal on the Part
  labels and the amber card labels, and navy on the Brazilian-form pills and the
  digits in the number grid, where teal would have contradicted the guide's own
  legend. Amber keeps every border, the dashed swatch and the reveal marker.
- Standardized the self-check labels to the Sessions 1 and 3 form: a Self-check
  label over a Test yourself heading.
- CEFR-ALIGNMENT.md now records that Session 4 also gives phone numbers and euro
  prices, with Session 11 covering shopping and prices in full. The file had
  credited prices to Session 11 alone while Session 4 was already teaching them.
- The answer key now prints. Printed on 25 August with the key closed, the ten
  questions appeared and every answer was missing. No CSS rule can open a closed
  reveal, so the guide now carries a short script that opens them for printing
  and restores the reader's state after. Four dead CSS declarations removed.

## 2026-08-24 — Correction to the 23 August entry
- The 23 August entry stated that tools/verb-trainer/index.html was a practice tool
  from an outside course. That is incorrect and is withdrawn. There was no outside
  course. Every HTML file in this repository was written for this project, to the
  owner's direction, and the Portuguese course materials that prompted the project
  were supplied as PDFs only.
- The verb trainer and its instructions page share a palette variant used nowhere
  else here, and the instructions page documents the trainer's own internal data
  structures. They are one piece of work, and both belong in this repository.
- The 23 August entry itself is left in place. This project corrects the record
  forward rather than editing what was already published.

## 2026-08-24 — Session 1
- Conformed Session 1 to house style: American spelling in eight places, and the
  three practice tools named in the guide are now links rather than plain text.
- Corrected four teaching errors: the avó stress example, which illustrated a rule
  it does not follow; a missing accent on português in a self-check question; the
  advice to use olá when parting, now até já; and the s-before-consonant rule,
  which gave only the voiceless half and now gives both.
- The footer no longer states more than CONTRIBUTORS.md discloses about review.
- Accessibility: the amber card label failed the 4.5:1 contrast minimum at 4.28:1
  and is now teal at 7.02:1. Amber keeps the card border, where it passes.
- Normalized the CSS variable names to the house set: --deep-teal is now --teal and
  --bright-teal is now --teal-bright.

## 2026-08-24 — Session 2
- Conformed Session 2 to house style: American spelling in thirteen places, and the
  six practice tools named in the guide are now links.
- Split the single answer key into nine per-item reveals, matching the pattern
  already used in Sessions 1, 5, 8, 15, 17, 18 and 19.
- Corrected the pronunciation hints for ele/ela and eles/elas. They were identical
  in the table while the listening section taught that the final vowel is the only
  difference, so the guide contradicted itself.
- Added a cultural note on Portuguese as the official language of nine countries,
  and on nationality and language not being the same thing.
- The footer no longer states more than CONTRIBUTORS.md discloses about review.
- CEFR-ALIGNMENT.md now records that Session 2 introduces estar a + infinitive as a
  set phrase, with Session 14 covering it in full, and names the conform brief as
  the authoritative record of content gaps.
- Accessibility: the amber example notes and the struck-through incorrect forms
  failed the 4.5:1 contrast minimum at 4.28:1 and are now teal at 7.02:1. Amber
  keeps the card border and the dashed swatch, where it passes.
- Normalized the CSS variable names to the house set: --grey is now --muted.

## 2026-08-24 — Session 3
- Conformed Session 3 to house style: American spelling in nine places, and the
  three practice tools named in the guide are now links.
- Split the single answer key into five reveals, one per exercise Part, so a
  learner cannot see the answers to the Part they are working on.
- Fixed the self-check numbering. Item 17 appeared twice; Part E now runs 18 to 21.
- Corrected two pronunciation hints that contradicted Session 1, which teaches
  that unstressed final vowels are reduced: cidade and chave.
- Corrected the threads section, which said the tu / você / o senhor ladder was
  taught later. Session 2 already teaches it.
- Removed a reference to a build summary that does not exist in the repository.
- Added a cultural note on the definite article before first names.
- Accessibility: the amber card label failed the 4.5:1 contrast minimum at 4.28:1
  and is now teal at 7.02:1. Amber keeps the card border and the dashed swatch.
- Normalized the CSS variable names to the house set: --teal-deep is now --teal.

## 2026-08-24 — Landing page
- Conformed index.html, which had never been part of any checklist and was missing
  from every file count until this week.
- Accessibility: the amber section headings failed the 4.5:1 contrast minimum at
  3.94:1 and are now teal at 6.61:1. Keyboard focus now reaches the footer links,
  which had no focus style.
- Corrected the page description, which said 15 practice tools when there are 16.
- Added a review-status line: no native European Portuguese speaker has read the
  guides yet, with a pointer to CONTRIBUTORS.

## 2026-08-24 — Root documents
- Added HISTORY.md, recording when the project was built and why the first commit
  contains work already done.
- Rewrote README.md. It had claimed that every European Portuguese form was written
  for Portugal usage, which CONTRIBUTORS.md contradicts, and described a commit
  routine that had not yet begun. Review status is now stated near the top.
- CONTRIBUTORS.md records that the co-author mechanism runs from the first commit
  forward, with earlier work in HISTORY.md and CHANGELOG.md.
- Rewrote SETUP.md, which named a public repository rather than a private one, gave
  a retired cadence, and pointed at a landing-page marker that does not exist.
- Added .gitignore, so macOS folder metadata stays out of the repository.

## 2026-08-23 — Repository reconstruction
- Installed the fourteen tools that were finished but had never been moved into
  `tools/`: verb trainer, conjugation guide, pronunciation, ser vs estar,
  prepositions, situational phrases, sentence builder, gender and agreement,
  imperfect past, listening trainer, listening exam, reading and writing,
  speaking practice pack, and shopping/clothing/colors.
- Replaced the file at `tools/verb-trainer/index.html`, which was a practice tool
  from an outside course and did not belong in this repository.
- Restored the correct LICENSE and README.
- Repointed the eight broken tool links in Sessions 5 and 11.
- Added CONTRIBUTORS.md and rebuilt the landing page around the A1 and A2 tracks.
- Added the Numbers, Time and Dates tool (`tools/numbers-time-dates/index.html`), which
  had been built but never installed. Every internal link in the repository now resolves.

## 2026-06-23
- Added Speaking practice pack for the CIPLE oral component
  (`tools/speaking-practice-pack/index.html`). Print-friendly examiner-style
  script for a live partner to run, covering Part 1 personal introduction,
  Part 2 picture-description cues and role-play scenarios, and Part 3 everyday-topic
  conversation. Includes four scene illustrations as inline SVG, eight role-play
  scenarios, a candidate survival-phrase bank, and a partner scoring sheet.
  European Portuguese throughout, Brazilian forms flagged. Aligned to CEFR A2,
  not certified by CAPLE.

## 2026-06 — Initial build
- Added the Verb Conjugation Trainer (present, past, and imperative).
- Added the Vocabulary Flashcards tool.
- Added the landing page, trainer instructions, MIT license, and learner-facing README.

<!-- Template for each new entry. Copy this block, fill it in, newest on top:

## YYYY-MM-DD — Session N
- What changed, in your own words.

-->