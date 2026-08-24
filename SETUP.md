# SETUP — Putting this repo under version control and publishing it later

A step-by-step guide for getting the toolkit into git, keeping a real record of the
work as it grows, and publishing it with GitHub Pages when it is ready. Written for
Acadia. First-time setup takes about 30 minutes. Each session after that takes a few
minutes.

Revised 24 August 2026. The earlier version of this file told you to make the
repository public, gave a cadence that has since been retired, listed a step that
cannot be done yet, and pointed at a marker in the landing page that does not exist.
All four are corrected below.

---

## What you are doing, and why now rather than later

Putting this folder under version control, so that every change from here on is
recorded with a date and a message explaining it. The repository starts **private**.
Nobody outside the family can see it. You publish later, when the guides have been
read by a native European Portuguese speaker and you are ready.

**Do this now rather than at the end.** Git records a change on the day it is made.
If the whole project is uploaded in one go at the end, the history shows the entire
toolkit appearing in a single moment, whatever it actually took to build. If the
repository exists from tonight, every piece of work from here forward lands in the
record as its own commit on its own day, and that is most of the work still ahead:
twenty guides to conform, sixteen tools, the shared stylesheet, and whatever a
native reader sends back.

The work already done is not lost either. `CHANGELOG.md` carries dated entries for
the June build and the 23 August reconstruction, written at the time. Those go in as
content, so anyone reading the repository sees a project that existed before its
first commit.

Nothing about anyone's practice scores is published, ever. Only the files and the
commit history.

---

## Part 1 — One-time setup

### Step 1. Make the .gitignore file first

This must exist **before** the first commit. It stops macOS from putting hidden
`.DS_Store` files into the repository. Those files record what a folder contained
when Finder last looked at it, including things since deleted, and once committed
they stay in the history even if you remove them later.

There is a file called `gitignore.txt` delivered alongside this guide. Move it into
the repo folder under its real name:

```
mv ~/Downloads/gitignore.txt ~/Portuguese-Toolkit/repo/.gitignore && ls -la ~/Portuguese-Toolkit/repo/.gitignore
```

Expected: one line ending in `.gitignore`. The leading dot makes it invisible in
Finder, which is normal.

### Step 2. Make the repository on GitHub

1. Go to github.com and create a **new PRIVATE repository**. Private is the whole
   point of doing this now. You can switch it to public in one click later.
2. Name it `portuguese-study-toolkit`, lowercase, hyphens, no spaces.
3. Leave "Add a README" unchecked. You already have one.
4. Leave "Add .gitignore" unchecked too. You just made your own.
5. Create the repository. GitHub then shows you a page of setup commands. Leave that
   page open.

### Step 3. Connect this folder and make the first commit

Run these one at a time, from Terminal. Each is a single line.

```
cd ~/Portuguese-Toolkit/repo && git init
```
Expected: a line saying an empty repository was initialised.

```
cd ~/Portuguese-Toolkit/repo && git status --short | awk 'END{print "FILES TO ADD: " NR}'
```
Expected: `FILES TO ADD: 42` or thereabouts. **If the number is much larger, or if
you see `.DS_Store` listed, stop.** The `.gitignore` did not land and Step 1 needs
redoing.

```
cd ~/Portuguese-Toolkit/repo && git add . && git commit -m "Initial build: 24 study guides, 16 tools, landing page"
```
Expected: a summary line with the number of files changed.

```
cd ~/Portuguese-Toolkit/repo && git branch -M main
```
Expected: no output. Silence means it worked.

Now copy the remote line from the GitHub page you left open. It looks like this,
with your own username:

```
cd ~/Portuguese-Toolkit/repo && git remote add origin https://github.com/YOUR-USERNAME/portuguese-study-toolkit.git
```

```
cd ~/Portuguese-Toolkit/repo && git push -u origin main
```

**On the password prompt.** GitHub stopped accepting account passwords in the
terminal some years ago. If it asks for one, you need a personal access token
instead: github.com → your picture → Settings → Developer settings → Personal
access tokens → Tokens (classic) → Generate new token, tick `repo`, and paste the
token where it asks for the password. Save the token somewhere safe; it is shown
once.

### Step 4. Check it arrived

Reload the repository page on GitHub. You should see `index.html`, the six documents,
and the `sessions` and `tools` folders. One commit. **You should NOT see any file
called `.DS_Store`.** If you do, tell whoever is helping before going further.

That is setup done. There is no Pages step yet, on purpose. Publishing comes later.

---

## Part 2 — The ongoing routine

Every guide and tool is built, but they still need conforming to house style one at
a time as they go up. That is the routine, and it is what builds the record.

**One session per commit. There is no weekly target.** An earlier version of this
file set two sessions a week. That was retired, because the accuracy pass makes each
visit substantially longer, and a rate written down becomes pressure to skim the part
of the work that cannot be rushed. The rate is whatever the work carries honestly.

Do not batch several sessions into one commit. A single mass rewrite produces one
commit nobody can explain and collapses months of real work into an afternoon.

### The routine, per session

1. Open the session's guide in `sessions/` in a plain-text or code editor.
2. Work checklists A and C in `project-docs/Conform-Brief.md` against that one file.
   In short: American spelling on the listed words only, real tool links, per-item
   reveals, standard section labels, a cultural note, a CIPLE line, normalized CSS
   variable names, teal rather than amber on any text, and the accuracy pass on the
   Portuguese itself. The brief is the authority; this is only a reminder.
3. Add a dated block at the top of `CHANGELOG.md` naming the session and what changed.
4. Commit with a message naming the session and the change, for example:
   `Conform Session 7: American spelling, tool links, per-item reveals`
5. Push.

**The shared stylesheet is not part of this routine.** It has its own build document
at `project-docs/Stylesheet-Build-Prompt.md` and it is a separate job. Until it
exists, note the deferral in the commit message and move on.

**Working from the commit queue.** When someone has conformed files for you,
`project-docs/Commit-Queue.md` holds one entry per pending commit: the files, the
hash to verify, the changelog block to paste, the commit message, and what to
understand before making it. Delete each entry as you go. An empty queue means
everything conformed has been committed.

### Credit on commits

Commits are made by Acadia. When Alora directed the change, or the concept came from
joint work, end the commit message with a blank line and her co-author line. Do not
put a co-author line on a commit that was Acadia's own execution of something already
settled. `CONTRIBUTORS.md` states the rule in full.

**Alora's email address is not chosen yet**, and it blocks the first co-authored
commit. Until it exists, no commit carries a co-author line.

---

## Part 3 — Publishing, when the time comes

Do not do this until a native European Portuguese reader has read the guides.
`CONTRIBUTORS.md` states publicly that this has not happened, and the landing page
says so too. That read is a gate, not a to-do.

When you are ready:

1. Repository → Settings → General → scroll to the bottom → **Change visibility** →
   make public.
2. Settings → Pages. Under "Build and deployment", set Source to *Deploy from a
   branch*, Branch to `main`, folder to `/ (root)`. Save.
3. Wait about a minute. The page shows a link like
   `https://YOUR-USERNAME.github.io/portuguese-study-toolkit/`
4. Open it. The landing page should load and every card should open. Test on a phone
   too.
5. **Click the three links to `CONTRIBUTORS.md` and `CHANGELOG.md`**, two in the
   footer and one in the note block. GitHub Pages runs Jekyll by default, which turns
   Markdown into HTML and can make those exact links 404 while they work perfectly on
   your own machine. If they break, add an empty file called `.nojekyll` at the top
   level of the repo and push. This is recorded as open question 8 in the conform
   brief and it cannot be tested before publication.
6. Add the live link to `README.md` under **Live site** and commit with the message
   `Add live site link`.

---

## Part 4 — Adding a whole new tool later

The repo has sixteen tools, so any existing tool folder works as a model.

1. Make a new folder under `tools/`, for example `tools/weather-seasons/`, and put its
   `index.html` inside. The file is always called `index.html`, never the tool name,
   so a URL ending in the folder works without a filename.
2. Open the landing page, `index.html` at the repo root. Find the section heading that
   best fits the new tool, for example `Learn and drill` or `Grammar and usage`, and
   copy one of the existing `<a class="tool" ...>` blocks inside the `<div class="grid">`
   below it. Paste the copy, then change the `href`, the `<h3>` title, and the
   description paragraph.
   *An earlier version of this guide told you to look for an HTML comment marking the
   tool cards. There is no such comment in the file. Copy an existing card instead.*
3. Commit: `Add weather and seasons tool to landing page`.

---

## If something breaks

- **Push is rejected, or it asks for a password.** See the token note in Step 3.
- **A link does not work on the live site.** URLs are case-sensitive and cannot
  contain spaces. Keep every filename lowercase with hyphens.
- **Page is blank, or 404, after publishing.** Pages is usually pointing at the wrong
  branch or folder. Re-check Settings → Pages is set to `main` and `/ (root)`.
- **A tool screen is blank after editing.** Almost always a missing comma or a "smart
  quote" pasted in from a word processor.
- **Want to undo.** Every commit is reversible in git history. Nothing is truly lost
  once committed, which is the main reason to start committing now rather than later.
