# CRJU 705 Modernization — Project Notes

*Last updated: November 27, 2026 (on the `s.mourtgos` Mac) — **`final-project.qmd` Step 3 now says the final model must have at least three predictors** (Scott, Nov 27, while grading Checkpoint 4; see "STATUS: Three-predictor minimum"). Before that, November 9, 2026 — **Session 11 (logistic regression, Nov 10) revised from Scott's slide list and published** (see "STATUS: Session 11 pass"; commits `bf29069` through `c644972`, gh-pages `8e24d0d`, three publishes through `./publish.sh`, its first runs on the `mourtgosstudio` Mac): the Bayesian versions are gone from the week, the code is simplified in the deck, lab, homework, demo, and practice, the Session 1 robbery model is re-shown with the plain formula and the equations in symbols, the deployment clip has a cartoon siren, and three course-wide decisions landed: **the final project model is frequentist only, the Session 11 code clinic and presentation-order draw are cancelled, and presentations are about 5 min + 2 min Q&A.** Before that, October 20, 2026 — **the live site was restored after the Oct 19 publish rolled most of it back** (see "STATUS: Live-site restore"; the Oct 19 publish shipped a stale `_site`, so the old ANOVA navbar, the old exemplar without the student examples, and the deleted ANOVA pages came back). **Publishing is now `./publish.sh` only, from either Mac** (it builds from what is on GitHub and prunes `gh-pages`; a hook blocks direct `quarto publish`). Before that, October 13, 2026 — **four redacted Fall 2025 student reports added to the exemplar page** (`media/final-project/`, new section `#student-examples` on `final-project-exemplar.qmd`), the one sanctioned exception to the no-student-work rule. See "STATUS: Student examples." Before that, October 11, 2026 — **midterm mechanics and the checkpoint schedule changed**: the exam's Setup block is run together with the internet on, then the internet goes off (study guide and Session 8 review slides updated); **Project Checkpoint 1 moved out of Homework 8 and is due with Checkpoint 2 on Sun Oct 18** (instructions for both on `weeks/week-09.qmd`). See "STATUS: Midterm week pass." Before that, September 29, 2026 — **ANOVA removed and the course cut to 12 sessions** (Nov 17 lost to travel): Session 8 = correlation + midterm review, regression = Session 10, logistic = Session 11, presentations = Session 12 (Dec 1); **filenames kept, so file numbers no longer match session numbers from 8 on** (map in CONVENTIONS.md); brms onboarding moved to Session 10; midterm Part 6 = correlation, Q14 = `bayes_prop_test()`. See "STATUS: Session 8 rebuild + 12-session calendar." Before that, September 28, 2026 — the Session 7 rebuild: "Real Questions, Real Tests" (four worked CJ examples with Sessions 1–6 tools, Lab 7 on COMPAS and Minneapolis stops, HW 7 = explore two datasets and choose one), the new Final-Project Data Options page with six course CSV copies, and the reusable "Where Is Zero?" explorer widget (`widgets/gap-explorer.js`, `R/gap-explorer.R`); plus Scott's decision to remove ANOVA (Session 8 becomes worked examples + midterm review, not yet built). See "STATUS: Session 7 rebuild." Before that, September 21, 2026 — the Session 6 rebuild (no Bayes factors or Cohen's d; the course function `bayes_prop_test()`; arrest-rate example in percent; new Lab 6 with no Exit Ticket; hw-06 on the crash data; R4DS Ch. 17). Before that, September 15, 2026 (overnight) — Session 6 aligned with Session 5 (factor line, clock times, no alphabetical flip; demo, hw-06 + key, practice-06 likewise); the repo renamed `crju705-site.nosync` to leave iCloud Drive sync; `_private` moved to `../crju705-private/` behind a committed symlink; iCloud diagnosed as the source of the duplicate-file junk. Before that, September 14, 2026 — the Session 5 pass: Scott's five deck fixes (Snow map label, the 100-intervals demonstration run twice, a width plot, one subtraction direction with clock times, the "does not cross zero" pictures), Lab 5 simplified again, hw-05 cut to what lecture and lab cover, R4DS Ch. 19 + 18 replaced by Ch. 16. Previously September 7, 2026 — the Session 4 rebalance: labs now practice the lecture instead of running a parallel wrangling thread, R4DS Ch. 7–8 dropped for Ch. 10, Session 3 trimmed to what was actually assigned. Before that August 25, 2026 — the first-week-of-teaching pass: the week-01 swirl-list rendering bug (found grading HW 1), the week-02 dispersion reorder, and the slide-overflow audit finally run for real (week 8's two overflows fixed). All shipped live. Working notes for picking this back up.*

## What this is

Rebuild of **CRJU 705** (master's CJ statistics, USC, Fall 2026) from the Fall 2025 materials. Two goals drove it:

1. **Modernize the R** — old base-R examples → tidyverse (dplyr/ggplot2/readr), native pipe `|>`.
2. **Fix two pain points from last year** — (a) data wrangling was introduced too late, so students hit the final project underprepared; (b) students found the first half repetitive/theoretical.

Textbook stays **Stanton, *Reasoning with Data*** (the only intro text doing frequentist + Bayesian side by side — non-negotiable). Added **R for Data Science (2e)** as a free parallel readings thread through the early weeks. Everything now lives on a **Quarto website** so Canvas just links to it instead of hosting individual files.

## Where everything lives

| Thing | Location |
|---|---|
| **Live site** | <https://smourtgos.github.io/crju705/> |
| **GitHub repo** | <https://github.com/smourtgos/crju705> (public) |
| **Working source** | `crju705-site.nosync/` (this folder) |
| **2025 archive (untouched source material)** | `../CRJU 705/` |
| **Colleague's course (lab template + datasets borrowed)** | `../CRCJ 8950 Spring 2026/` |
| **Keys, exams, CHANGES logs (`_private/`)** | `../crju705-private/`, reached through the committed symlink `_private` (iCloud-synced, not in git; since Sep 14, 2026) |

Source directories, in student-facing terms: `weeks/` (hub pages — objectives, story, links), `slides/` (reveal.js decks), `labs/`, `homework/`, `demos/` (per-session "lecture written down" walkthroughs, self-contained), `practice/` (ungraded problem banks, collapsed solutions), `final-project-exemplar.qmd` (+ downloadable script; since Oct 13, 2026 it ends with four redacted Fall 2025 student reports, PDFs in `media/final-project/`). `syllabus.qmd` renders **both HTML and PDF** — `_site/syllabus.pdf` is a build artifact, not committed, so it only reaches students on a publish. Note `weeks/week-13.qmd` is **presentations** (the old help-session page was deleted and week-14 renamed into its place). Non-public: `_private/keys/` (HW answer keys `hw-02` to `hw-12`, lab keys `lab-05` to `lab-08` and `lab-11`), `_private/exams/` (as of Nov 27, 2026: the approved, given `midterm-2026.R` and `midterm-2026-answer-key.R`, `bayes.R`, `midterm-2026-offline-kit/`, the 2025 original and key, `superseded-2026-10-11/`, and the ANOVA pre-fit material in `retired-anova-2026-09-29/`), `_private/class-aids/` (the Session 6 recap and the projectable Your Turn code-alongs for Sessions 7, 8, and 11), `_private/notes/` (per-week CHANGES logs + the midterm review checklist).

## How to work on it

```bash
# from crju705-site.nosync/
git pull                  # FIRST, every session: the other Mac may have pushed
quarto preview            # live local preview while editing
quarto render             # build the whole site to _site/, inspect it
# then publish (the ONLY way, from either Mac):
git add -A && git commit -m "..." && git push
./publish.sh --dry-run    # full build from what is on GitHub + checks + stale list
./publish.sh              # same, then publish and delete stale files from gh-pages
```

**Publishing goes through `./publish.sh` only (since Oct 20, 2026).** It refuses to run unless
the repo is clean and identical to GitHub, deletes `_site`, renders the whole site, refuses to
publish if the render changed any tracked file (commit a re-executed `_freeze` first), runs
privacy checks, publishes `--no-render`, then deletes from `gh-pages` everything the build no
longer produces. So what goes live is always exactly what is in git, whichever Mac runs it. A
Claude Code hook (`.claude/settings.json` here and `Fall/.claude/settings.json`) blocks any
direct `quarto publish` run through Bash. The manual steps below (`comm -23` audit, worktree
cleanup) are what the script now does; they stay for reference.

**If `git push` fails with `HTTP 400` / "the remote end hung up unexpectedly"** (seen Oct 11, 2026 on a push carrying re-rendered figures), retry as `git -c http.postBuffer=524288000 push`. `quarto publish` pushes `gh-pages` itself, so prefix it with `GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=http.postBuffer GIT_CONFIG_VALUE_0=524288000`. Neither changes a saved git setting.

**Prefer `--no-render` when you have just verified a clean build.** Without it,
`quarto publish` re-renders, and you then ship output you never inspected.

**⚠️ `--no-render` ships ALL of `_site`, not just what you just rendered (Oct 19, 2026 incident).**
`_site` is gitignored, so each Mac's copy is only as fresh as that Mac's last *full* render. On
Oct 19 the `mourtgosstudio` Mac rendered only the Session 10 pages, then published `--no-render`:
every other page went live from a `_site` last fully built before Sep 29 (old 13-session ANOVA
navbar, ANOVA pages back, exemplar without the student examples). **Before any `--no-render`
publish, run a full `quarto render` on that machine** (about 2 minutes; `_freeze` keeps brms from
re-running), then confirm the build against what is live. A quick check: `grep -c "Correlation +
Midterm Review" _site/index.html` must print 1. The same publish also shipped a Claude Code
worktree (`.claude/worktrees/...`) because the `media/` and `data/` resource globs matched inside
it; `_quarto.yml` now has `"!.claude/"` under `resources` (tested Oct 20).

**Two machines (since Sep 14, 2026).** The repo moves between Scott's Macs through
GitHub only (it is `.nosync`, so iCloud no longer carries it); `_private/` moves through
iCloud only (it is a symlink to `../crju705-private/`, which is synced and gitignored).
So: `git pull` before every session, push before switching machines, and expect
`_private/` to arrive a little later than the clone on a fresh machine. The full
two-machine workflow, including how a Claude Code session on the other Mac picks this
up, is in `../PROJECT_NOTES.md` under "Working from two computers."

**⚠️ This repo lives inside iCloud Drive sync, and the sync daemon breaks build
hygiene.** Diagnosed Sep 14, 2026: `~/Documents` carries the
`com.apple.file-provider-domain-id` xattr and `brctl status` shows CloudDocs syncing
it, with a sync landing minutes after every render. Two symptoms, both seen that
night:

1. **Conflict duplicates.** Copies named `name 2.png`, `index 2.html`,
   `syllabus 2.pdf`, `resources.qmd 3.json`, … appear next to the originals in
   `_freeze/`, `_site/`, `.quarto/`, and `_private/` shortly after a render. Two such
   PNGs had already been committed under `_freeze/` and published to `gh-pages` by
   an earlier pass (weeks 1 and 2); both were removed from the repo and the branch
   on Sep 14. `_site` is gitignored, so **git never warns about junk there, and
   `quarto publish` (copy-over) would ship it.**
2. **Resurrected intermediates.** A project render writes each page beside its
   source and then moves it into `_site`; the daemon uploads the intermediate and
   later puts it back. After a clean `git add -A` commit, `syllabus.html` +
   `syllabus_files/`, `homework/hw-05.html`, `labs/lab-05-intervals.html`,
   `demos/demo-05-confidence-intervals.html` + `_files/`, and
   `slides/week-05-confidence-intervals_files/` reappeared next to their sources
   with render-time mtimes. Deleted.

**The repo itself left iCloud that night** (renamed `crju705-site.nosync`), and no
duplicates have appeared in it since. `_private/` is still synced (it is a symlink to
`../crju705-private/`), so the check below matters there, and it is cheap insurance
after any render. **List first, delete only what the list shows.** A bare
`find -name "* [0-9].*" -delete` is not safe outside the repo: legitimate names such
as `Problem Set 4.docx` or a student's `Exercise 1.2.5 5.R` match it too. An iCloud
conflict copy is `name N.ext` sitting *next to* its original `name.ext`, so test for
the original:

```bash
# from the repo root: iCloud conflict copies = "name N.ext" whose "name.ext" exists beside it
find . \( -path ./.git -o -path ./.claude \) -prune -o -name "* [0-9].*" -type f -print \
  | while IFS= read -r f; do o="$(printf '%s' "$f" | sed -E 's/ [0-9]+(\.[^.]+)$/\1/')"; [ -e "$o" ] && echo "$f"; done
# review that list, then delete exactly those paths; then:
git status --short      # must be empty of stray .html/_files next to sources
```

The `* [0-9].html` ignore rule is not protection: it only hides junk from
`git status`.

**⚠️ Publishing gotcha — `quarto publish` is copy-over, NOT sync.** It copies `_site`
onto the `gh-pages` branch but does **not delete** files that disappeared since the
last publish. In August 2026 this left `weeks/week-14.html` live and reachable for
weeks after the 13-session renumber, still serving "Fourteen sessions ago" and
pointing at the deleted help session. Nothing linked to it, so nothing surfaced it.
After any rename or deletion, audit and clean the branch by hand:

```bash
git fetch -q origin gh-pages
git ls-tree -r --name-only origin/gh-pages | sort > /tmp/ghp.txt
(cd _site && find . -type f | sed 's|^\./||' | sort) > /tmp/loc.txt
comm -23 /tmp/ghp.txt /tmp/loc.txt        # on gh-pages but NOT in _site = stale
```

Remove stale files via a worktree (`git worktree add <tmp> gh-pages`, `git rm`,
commit, push, `git worktree remove`), then re-check the URL 404s.

**⚠️ Publishing gotcha — GitHub Pages builds can hang.** `quarto publish` pushes the
built site to the `gh-pages` branch, but GitHub's Pages builder then has to deploy
it, and it occasionally sticks in "building" for 15+ minutes (happened twice in
July 2026; also sent Scott spurious "Page build failed" emails during initial setup).
The live site serves STALE content until the build completes. After publishing:

```bash
# check the build finished:
gh api repos/smourtgos/crju705/pages/builds/latest --jq '.status'   # want: "built"
# if stuck on "building" for >5 min, kick it:
gh api -X POST repos/smourtgos/crju705/pages/builds
```

Then hard-refresh the browser (Cmd+Shift+R) — reveal.js decks cache aggressively.

**⚠️ Content gotcha — never put a meaningful number in a Markdown ordered list.** Markdown
renumbers ordered lists **sequentially from the first item**, so a list written `1.` `2.`
… `8.` `12.` `15.` renders as **1–10** and the real numbers vanish silently — no warning,
and the source still *looks* correct. This bit for real in Week 1 2026: the week-01 swirl
lesson list used swirl's own menu numbers, and four of thirteen students did the wrong two
lessons. **If a number is data — a menu position, a step ID, a statute or exercise number —
make it literal text** (bulleted list with the number in bold, or a table). To check the
whole source at once, flag any adjacent ordered-list pair where the second number isn't
first + 1 (skip fenced code blocks — chunk contents are full of `1.`-looking lines):

```bash
# quick, noisy version — eyeball the hits; a real check needs fence awareness
grep -rn --include="*.qmd" -E '^\s*[0-9]+\.\s' . | grep -v '^\./_site/' | grep -v '^\./_freeze/'
```

**⚠️ Render gotcha — `quarto render` takes ONE input file.** `quarto render a.qmd b.qmd`
does not render both: the extra paths get misparsed, the run half-fails with only a
WARN, and `_site` silently keeps stale HTML. Render multiple files with a shell loop
(`for f in …; do quarto render "$f"; done`) or do a full project render. Also: stale
`*.rmarkdown` intermediates left in `slides/` by an interrupted render will crash the
NEXT full render (globbed as targets, then not found) — delete them if a render dies.

- **`CONVENTIONS.md`** is the rulebook — read it before adding anything. File naming, slide YAML template, lab structure, code style, the video rule, the slide-density rule.
- **Answer keys & exams** live in `_private/` — that folder is BOTH render-excluded (in `_quarto.yml`) AND gitignored, so it never reaches the public site or git history. Render a key locally on demand: `quarto render _private/keys/hw-0N-key.qmd --to docx`.
- **After any `_quarto.yml` change**, re-check nothing leaked. The old `grep "answer" | grep key` check is RETIRED (public pages now legitimately contain "answer" near "key" — join keys, practice solutions). Current checks, both must return nothing:
  ```bash
  grep -ril "answer key" _site/ --exclude-dir=site_libs
  find _site -name "*key*" -not -path "*site_libs*"
  ```
  (And don't name chunks `key-*` in public pages — the `find` will flag the figure files.)

  **If the `find` check trips, look in `_freeze/`, not just `_site/`.** `_freeze` is
  git-tracked, so a stale figure there is recopied into `_site` on every render and the
  check keeps failing no matter how often you delete it from `_site`. That is exactly
  what happened with `key-figure-1.png`, orphaned by a July chunk rename to
  `headline-figure` and only truly fixed in August by deleting it from `_freeze`.

**⚠️ Two cosmetic build quirks, neither harmful:**
- Renders sometimes emit duplicate `bootstrap-<hash>.min 2.css`, `min 3.css`, … in
  `_site/site_libs/bootstrap/` — byte-identical, ~500 KB each, referenced by nothing.
  Reproducible even from an empty `_site`. Sweep before publishing:
  `find "_site/site_libs/bootstrap" -name "*min [0-9]*.css" -delete`
- A clean rebuild (`rm -rf _site && quarto render`) is cheap because `_freeze` caches
  the R execution — no brms refits — and it is the only way to guarantee `_site` holds
  nothing stale. Worth doing before any publish that involved a rename or deletion.

**⚠️ PDF output requires xelatex.** `syllabus.qmd` sets `pdf-engine: xelatex` and this is
load-bearing, not stylistic: the page contains `² · – — →` and curly quotes, every one of
which is a hard failure under the default pdflatex. Any new PDF-rendered page needs the
same. kableExtra tables also **float** in LaTeX and will drift pages away from their
introducing text — branch on `knitr::is_latex_output()` and pin with
`latex_options = "HOLD_position"` plus `\usepackage{float}` (see the grading table).

## Design decisions (already made — don't relitigate)

- **12 sessions since Sep 29, 2026** (ANOVA cut, Nov 17 lost to travel): 10 content + midterm (S9) + presentations (S12, Dec 1); the code clinic + presentation-order draw that were to sit at the end of S11 (logistic, Nov 10) were **cancelled Nov 9, 2026**. History: **13 sessions** (Aug to Sep 2026): 11 content + midterm (S9) + presentations (S13). Was 14 with a dedicated project help session at S13; the Tuesday calendar left only 13 teaching days, so the help session was cut and folded into S12's final half hour as a code clinic + presentation-order draw. See `_private/notes/CHANGES-calendar-2026.md`.
- **R4DS threaded through S2–S6** as readings, alongside Stanton. **(Superseded in part, Sep 7 2026 — see "The lecture/lab split" below: the labs are no longer the wrangling thread.)**
- **(Aug 2026) R4DS exercises are GRADED homework, not self-check** (Scott's call). A curated subset per week — chosen for what the final project needs, not for coverage — submitted in the *same* `.R` script as that week's problem set, under a `# ---- R4DS ----` header. They live as a numbered section of `hw-02`…`hw-05`; Session 1 has no `hw-01.qmd`, so its set is submitted with the swirl scripts. **Every exercise section number was verified against the live r4ds.hadley.nz chapters** — do not add more from memory. Ch. 5 has only one exercise block (5.2.1, the pivot sections have none) and Ch. 8 has none.

  **(Sep 7, 2026) The arc changed.** It is now S1→S2 Ch. 1–2 · S2→S3 Ch. 3–4 · S3→S4 **Ch. 5 only** · S4→S5 **Ch. 10 (EDA)** · S5→S6 **Ch. 16 (Factors)**. **Ch. 6, 7, 8, 18, and 19 are no longer assigned** — Ch. 6's RStudio Project substitute was cut with the rest of the Session 3 over-assignment (the instruction survives in Lab 4's workflow-hygiene section), and Ch. 7–8 were dropped when Lab 5 stopped being an import lab. Chapter 10's exercises are **10.3.3 #1/#2/#3 and 10.4.1 #2**; the others were rejected because 10.5.1.1 #4 and #6 need `lvplot` and `ggbeeswarm` (not installed) and 10.5.3.1 #5–#6 reference `smaller`, an object defined only in the chapter prose. **Chapter 10's URL is `EDA.html`, capitalized — `eda.html` 404s.** **(Sep 14, 2026)** Ch. 19 + 18 gave way to **Ch. 16 (Factors)**, URL `factors.html`, because the factor-levels line ("tell R which group comes first") is now what Session 5's two-group comparison and Lab 5 turn on. Its exercises are **16.3.1 #2, 16.3.1 #1, 16.4.1 #2, and 16.5.1 #2** (the last with a runnable `fct_collapse()` scaffold in the prompt, since the raw exercise means typing sixteen inconsistent level strings); 16.5.1 #1 was rejected as a four-step pipeline plus a line plot, 16.4.1 #1 as Week 2's mean-vs-median again, and 16.3.1 #3 / 16.4.1 #3 / 16.5.1 #3 as doc-reading. `gss_cat` ships with forcats, so nothing to install. Lab 6 (joins) is now the only thing that still assumes Ch. 19 — see the TODO.
- **Theory taught simulation-first** on real data (the fix for "repetitive/theoretical").
- **Anchor dataset = real Chicago 2025 crime**, at two levels (see below), running through lecture examples all semester. Labs rotate the colleague's simulated datasets for breadth.
- **Meets Tuesdays, 6:00–8:45 pm, Currell College 204** (confirmed Aug 2026). Blackouts: Oct 27 conference, Nov 3 election day, **Nov 17 instructor travel (added Sep 29)**, Nov 24 Thanksgiving. Fall break is Thu–Fri and misses Tuesdays.
- **Homework is due Sunday 11:59 pm** ahead of the next session (was "noon Tuesday," which only made sense under the old Wednesday meeting pattern).
- **Slides = Quarto reveal.js**, rebuilt from the old PowerPoints.
- **Pipe = `|>`** (native), because R4DS uses it. Materials note that `%>%` (which Scott uses by habit, and Stanton uses) is equivalent.
- **Improvements to slides are logged** in `_private/notes/CHANGES-week-NN.md` for Scott's review — see below.
- **(Phase 3) Bayes is threaded, not concentrated**: intuition seeded S1, theorem taught S3, machinery S6 (`bayes_prop_test()`, again in S7 and midterm Q14), `brms` for regression in S10. **Since Sep 29 correlation (S8) is frequentist only; since Nov 9 Session 11 and the final project model are too.** Don't move it back into one deck.
- **(Phase 3) Demos + practice banks are the missed-class recovery path** — a deliberate choice over recorded lectures. Slides may depend on `R/setup.R`; demo pages must NOT (public URLs, plain colors, visible setup).
- **SUPERSEDED Sep 29, 2026: ANOVA is cut.** Its three dependencies were re-homed first: brms onboarding → Session 10 (regression deck/lab/demo, plus a brms install + one test fit in Checkpoint 2, due Oct 18); the midterm's ANOVA + pre-fit `.rds` → Part 6 correlation and a `bayes_prop_test()` Q14; Checkpoint 1 → Homework 8 (the old hw-10 file). The original August reasoning follows. **(Aug 2026) ANOVA is demoted, not cut.** Scott's read — ANOVA is near-absent as a final model in CJ journals — is correct, but S8 is really the **`brms` onboarding session**: it is where students install brms/emmeans, meet the Stan compile pause, and learn the crossing-0 interval rule, all of which S11's lab and demo explicitly depend on (`labs/lab-11-regression.qmd:114,139`, `demos/demo-11-regression.qmd:262`). The midterm's Bayesian half and Project Checkpoint 1 also ride on S8. So the machinery was compressed (−3 slides) and reframed (+3 slides: where ANOVA actually lives, the workflow is the point, it was regression all along) while the session, the midterm, and the checkpoint stayed put. **Don't cut S8 later without re-homing brms onboarding first.**
- **(Aug 2026) S2 dispersion order: chart, then practice, at every step.** Scott's call while
  teaching it. The three "Seeing the Machinery" charts are interleaved with the practice
  slides rather than grouped after them, and "Practice — Variance and SD" is split so
  "Standard Deviation, in Words" sits *between* the variance practice and the SD practice —
  students meet the concept in words before computing it. Don't re-group the charts.
- **(Phase 3) Grade weights 45/25/30** (HW·labs·in-class / midterm / project), project 30% split 22 report + 8 presentation (split still a draft); final model reported in **both traditions** (**SUPERSEDED Nov 9, 2026: the final model is the frequentist fit only; `brm()` is not required for the project**); presentations 8 min + 2 Q&A (**since Nov 9, 2026: about 5 min + 2 min Q&A**); midterm ships a pre-fit brms `.rds` (never a live Stan compile in the exam; retired Sep 29, 2026).

## The anchor dataset

Built by `R/build-anchor-dataset.R` (reproducible; raw downloads go in gitignored `data-raw/`). Codebook + caveats on the site: `chicago-data.qmd`.

- **`data/chicago-crimes-2025.csv`** — 30,000-incident random sample (seed 705) of real 2025 Chicago Police data. Columns incl. `primary_type`, `crime_category` (Violent/Property/Other, course-defined), `arrest`, `domestic`, `community_area`, `hour`, coords.
- **`data/chicago-areas.csv`** — all 2025 incidents aggregated to the 77 community areas, joined with CMAP/ACS socioeconomic covariates (poverty, unemployment, income, education, race, rent…). Has `high_violence` (binary) for the logistic-regression week.

Lab datasets (from colleague, CSV-cleaned, in `data/`): `prisoners`, `neighborhoods`, `cities-wide`, `reentry-wide`, `crash-ak` (+ `.xlsx` twin), `officers`, `population-data`.

## STATUS: Three-predictor minimum (November 27, 2026) COMPLETE ✅ — shipped live

Commit `c41c4c2`; `./publish.sh --dry-run`, then `./publish.sh`, from the `s.mourtgos` Mac (gh-pages `a7dd218`). The live page showed the sentence about a minute later; the navbar, the stylesheet, the exemplar, the Session 11 deck, and `project-data.html` all returned 200. The publish also deleted the other Mac's three Quarto 1.8 `site_libs` files, as expected.

Scott, grading Checkpoint 4 on Nov 27: the final project model needs **at least three
predictors**. He had said so in class in Session 11, but no page stated it (Checkpoints 1 and 2
on `weeks/week-09.qmd` say "2 or 3 candidate predictors," Checkpoint 3 in `hw-11.qmd` says "2 to
3 predictors," and `hw-12.qmd` gives no number). Four Checkpoint 4 models had two. **One sentence
added to `final-project.qmd` Step 3:** "...for credit, and your final model must have **at least
three predictors**." Nothing else changed; the exemplar's model already has four
(`intox_any + night + weekend + driver_age`). Left as they are (past assignments): the Checkpoint
1 to 3 wording above, which next year should say "at least 3." A paste-ready Canvas reminder is in
`Fall/Homework Assignments/Week 11/_grading/week-11-canvas-announcement.md` (iCloud, not git).

## STATUS: Session 11 pass (November 9, 2026) COMPLETE ✅ — shipped live

Scott's slide-by-slide list for the logistic deck, plus "simplify the code everywhere this week" and "remove the Bayesian versions." Content commit `bf29069`, then published with `./publish.sh` the same evening (the first run on the `mourtgosstudio` Mac). Itemized in `_private/notes/CHANGES-week-12.md` (Nov 9 section).

- **Deck (`slides/week-12-logistic.qmd`), final state: 43 slides, audit 0 of 43 twice.** "This Week" (no "currency," no "confusing odds with probability"), "Where We've Been," then a recap slide re-showing Session 10's 3D plane (same seed-42 chunk, height 410) under $Y = b_0 + b_1 X_1 + b_2 X_2 + e$. The Session 1 robbery recap: Promise, the data table, the map video, predictors, outcome, then **"The Machinery, Reopened"**: the three-predictor equation in symbols, the robbery version in words, the code, and one bullet (`glm()` is `lm()` plus `family = binomial`). **The formula lost `0 +` and `scale()`** (Scott, Nov 9): `glm(future_hit ~ day_of_year + prior_robberies_in_zone + zone, ...)`; a hidden chunk makes Downtown the reference zone (predictions identical to the original parametrization). **The robbery output is not shown** (Scott's second look cut the table and reading slides); the recap closes with the Session 1 "Predicted Risk by Zone" video and the "Strategic Deployment" cop-car video, now with a cartoon siren (`media/week-12/deploy_cars_west_siren.mp4`). A section slide "Linear vs. Logistic: What's the Difference?" opens the Road and Hill. **"Watch Linear Regression Fail" is three slides** on one set of axes (0 to 12 study hours): dots; the straight line with three labeled recruits (-15%, 45%, 105%) and shaded impossible zones, "18 of these 100 recruits get an impossible prediction"; then the curve (1%, 38%, 98%). Odds: "The Model You Already Know," "Step 1: Probability to Odds" (table only), "The Logistic Model," EXPONENTIATE (one line: subtract 1, read as a percent change in the odds). Cars: `cars_model <- glm(am ~ hp + wt, data = mtcars, ...)`, `exp(coef()) |> round(4)`, a typed two-row tibble for `predict()`; the 3D surface is plot only (`echo: false`). Chicago: `exp(coef())` and `exp(confint())` on one slide, the three bullets on "Reading the Odds Ratios," cases, "How to Report It" (the quote alone). Removed from the July deck: the Rosetta Stone tables, Two Traditions, the whole Bayesian section, Making a Binary Outcome, Look First, the Bayesian real-data and reporting slides, Your Turn, Building the Surface, the recorded-tour video slide (the mp4 still shows the 2025 transposed surface; the file stays in `media/week-12/`), the Session 1 timeline-plot slide. "Multiplies the odds by" language is gone everywhere: **"increases the odds by 45%"** is the course phrasing. `high-violence` is `high violence` (Scott). A deck-local CSS rule (560px) lets `summary()` fit, as in Session 10.
- **Lab 11 (`labs/lab-12-logistic.qmd`).** No brms, no S-curve plot, no `plogis()` by hand, `exp(coef())` + `exp(confint())`. **The Your Turn no longer uses lubridate:** the question is Homework 6's as a model, `anyone_hurt ~ intox_any + driver_age + num_vehicles` (OR 1.91 [1.72, 2.13]; driver age 1.000 [0.998, 1.002], the honest null; vehicles 1.27), two typed crash profiles (42% vs 64%, baseline 48%), the translation drills, and a `severity` stretch (intoxication's OR falls to 1.10, severity 5.7: a predictor that is partly the outcome). Instructor files: `_private/keys/lab-11-key.R` and `_private/class-aids/session-11-your-turn-code.R`, both run clean against the live CSV.
- **HW 11 (`homework/hw-12.qmd`) and its key.** Item 1 is "Fit your final model" (frequentist); the "both fits" bullet became "include the 95% confidence interval." The key's "Bayesian option (equally full credit)" section is deleted (the long-open conflict is closed); clinic references gone.
- **Demo and practice** mirror the deck: no brms, no Rosetta tables, no heatmap surface, no `plogis()` checks; practice Problem 6 (brms output reading) deleted. The practice bank still models `injury ~ intox_any + num_vehicles`, a two-predictor version of the lab's model (noted on the page).
- **Course-wide (Scott's decisions, Nov 9):** `final-project.qmd` Step 3 and the rubric row now require the frequentist fit only ("The Bayesian `brm()` fit from Session 10 is not required for the project"); the exemplar lost its Bayesian twin and both-traditions language (and `final-project-exemplar-script.R` its brms block); the warning callout under the student examples stays but no longer mentions traditions. **Code clinic and presentation-order draw cancelled:** removed from the deck, hub, `schedule.qmd`, `syllabus.qmd`, `hw-12.qmd`, `final-project.qmd` (timeline row deleted), and `weeks/week-13.qmd`. **Presentations are "about 5 minutes + 2 minutes of questions"** on `final-project.qmd` (format, timeline, "at about 5 minutes you'll be asked to wrap up") and `weeks/week-13.qmd`. Order wording, pending Scott: "Presentation order will be announced before Session 12."
- **Verification:** eleven pages rendered one at a time, exit 0; the rendered deck has no `brm`, `Bayes`, `Rosetta`, `clinic`, `Your Turn`, `8 min`, `high-violence`, or `ladder`; no em or en dashes in any edited student-facing file; overflow audit v3 0 of 44 on two runs (three overflows fixed first: plane plot height, `{.smaller}` on the predict slide, the coefficient bullets moved to their own slide "Reading the Odds Ratios"); lab key and code-along run top to bottom with Rscript and every typed number matched; five orphaned `_freeze` figures from deleted chunks removed.
- **Scott's second look (same evening, deck): 43 slides.** "Currency of logistic regression" and "without confusing odds with probability" removed; the equations are the actual symbolic ones ($Y = b_0 + b_1 X_1 + b_2 X_2 + e$ on the plane recap, three variables; the three-predictor form over the robbery code), since the words version was his shorthand; the timeline-plot slide is gone; the robbery output slides ("The Table You Couldn't Read in August", "Reading It With Today's Eyes") are gone and "The Machinery, Reopened" ends with the `glm()` = `lm()` + `family = binomial` bullet; "Strategic Deployment" (Session 1's cop-car video) follows "Predicted Risk by Zone"; a section slide "Linear vs. Logistic: What's the Difference?" precedes "The Road and the Hill"; the "Step 2" line and the "effect, uncertainty, probability" line are gone. Demo and hub wording matched. **Scott's taste, confirmed again: no coined phrases ("currency"), no summary lines that restate the slide, and equations in symbols, not words.**
- **Siren on the deployment clip (Scott's ask).** `media/week-12/deploy_cars_west_siren.mp4` is the Session 1 clip plus a synthesized cartoon siren; the Session 1 file is untouched and Session 1's deck still uses it. Regenerate with (from the repo root; `PH` is the phase of a 750 Hz tone swept plus or minus 250 Hz at 1.3 Hz):

  ```bash
  PH='(2*PI*750*t-192.3*cos(2*PI*1.3*t))'
  ffmpeg -y -i media/week-01/deploy_cars_east_in.mp4 -f lavfi -i "aevalsrc=exprs='0.22*(sin($PH)+0.35*sin(2*$PH)+0.15*sin(3*$PH))':s=44100:d=4" -filter_complex "[1:a]afade=t=in:d=0.15,afade=t=out:st=3.3:d=0.7[a]" -map 0:v -map "[a]" -c:v copy -c:a aac -b:a 96k -shortest -movflags +faststart media/week-12/deploy_cars_west_siren.mp4
  ```

  Louder: raise `0.22`. Faster wail: raise `1.3` (and recompute `192.3` as `250 / rate`). ffmpeg lives at `/opt/homebrew/bin/ffmpeg` on both Macs (the `s.mourtgos` Mac checked Nov 27, 2026; present there, the command not yet run there).
- **Not done:** Canvas (HW 11 and Final Project assignment text may still say "both traditions" and "code clinic"); `weeks/week-06.qmd` still says every later method runs in both traditions (narrative, Session 6 hub); the optional retarget of the practice bank to `fatal`.

## STATUS: Live-site restore (October 20, 2026) COMPLETE ✅ — shipped live

Scott noticed the Final Project page's "four real reports" link opened the exemplar but never reached the student examples. **Cause:** the live exemplar had no `#student-examples` section. The Oct 19 publish (gh-pages `17ad2c4` and `0e37def`, from the `mourtgosstudio` Mac) pushed a stale `_site` (see the `--no-render` gotcha under "How to work on it"). That rolled back every page not re-rendered that day: the navbar went back to "Session 8 · Comparing 3+ Groups (ANOVA)" and Sessions 10 to 13, the Session 8 and 11 pages and the decks were pre–Sep 29 versions, and the ANOVA pages deleted on Sep 29 came back. The Session 10 pages were correct.

- **Fix:** `git pull`, then a full `quarto render` on the `s.mourtgos` Mac (Quarto 1.7.32, the copy bundled with RStudio; that Mac has no other Quarto. The other Mac has 1.8.27). No freeze entry re-executed. The visible text of every page was compared against gh-pages: apart from the restored passes, the only differences were the navbar, and the Session 10 pages matched exactly. Then published `--no-render` (commit `c814e09`). Checked live: the link lands on the student-examples table, all four PDFs are linked, and the navbar is correct.
- **Also in `c814e09`:** `"!.claude/"` added to `resources` in `_quarto.yml`. Two orphaned `chi-resid-1.png` residual plots (no page references them since diagnostics were removed) were dropped from `_freeze` (Lab 11 and the week-11 deck).
- **The stray `.claude/worktrees/bold-volhard-1820af/` copy on gh-pages (50 files) was checked: all 50 are byte-identical to course data, media, and the exemplar script that were already public. Nothing private shipped.**
- **Stale files deleted from `gh-pages` with Scott's OK** (gh-pages `6fcc720`): 72 files, namely the ANOVA pages again (`weeks/week-08.html`, `slides/week-08-anova*`, `labs/lab-08-anova*`, `demos/demo-08-anova*`, `homework/hw-08.*`, `practice/practice-08*`), the 50 `.claude/` copies, and 3 unused Quarto 1.8 `site_libs` files. Their URLs return 404.
- **So it cannot happen again (Scott: working between the two computers must not cause problems):** `publish.sh` is now the only way to publish (see "How to work on it"). A hook blocks direct `quarto publish`, and `.claude/worktrees/` is gitignored.
- **`publish.sh`, commits `f356d4b` and `1df9f85`.** Tested on the `s.mourtgos` Mac only: two full `--dry-run`s passed every stage (clean repo, render left git untouched, sanity checks, no stale files), and an untracked file made it stop at step 1 as intended. The answer-key check was broken in the first version (grep options after `--`, so it silently checked nothing). It was fixed in `1df9f85` and now catches a planted link to `_private/keys/`. The hook was tested on 12 commands (every form of a direct publish blocked, including through RStudio's Quarto, `$QUARTO`, and env-var prefixes; `./publish.sh`, `quarto render`, and greps of these notes allowed). Known limit: a direct publish through an arbitrarily named variable (`"$Q" publish`) is not caught.
- **Edit notes with the Edit tool, not a Bash heredoc,** when the text quotes a publish command; the hook reads Bash commands only and may block a heredoc whose text starts a line with one.
- **On the `mourtgosstudio` Mac:** `git pull`, then publish only through `./publish.sh` (it rebuilds, so that Mac's stale `_site` no longer matters). It has not been run there yet. The worktree `.claude/worktrees/bold-volhard-1820af/` inside the repo there is now gitignored and kept out of `_site`; delete it if its session is done.

## STATUS: Session 10 pass (October 19, 2026) COMPLETE ✅ — shipped live

Scott's slide-by-slide list for Session 10 (deck, Lab 10, HW 10 + key, hub). Full detail in `_private/notes/CHANGES-week-11.md` (last section). Headlines: **diagnostics (residual plots, VIF) are out of Session 10 entirely**, including Checkpoint 3; `car` is no longer installed for it (the deck still loads `car` for `avPlots()`); **no fixed "crosses 0 = no effect" rule** for posteriors (students judge how much probability is enough); HW 10's cleaning code is all given. Gotchas: `mcmc_areas()` ignores `expand_limits()` (use `coord_cartesian(xlim = c(0, NA))`); the theme caps code/output boxes at 400px, so long `summary()` output on its own slide scrolls unless raised (deck-local CSS). Demo-11 and practice-11 were aligned the same night (diagnostics problem removed, later problems renumbered). The final-project rubric's "assumptions/diagnostics addressed" became "results interpreted honestly, including the limits of the data" (commit `ead5ee0`). Scott's standing taste from this pass: no filler or cute asides on slides; model output before its explanation.

## STATUS: Student examples on the exemplar page (October 13, 2026) COMPLETE ✅

Scott's ask: put four redacted final project reports from Fall 2025 on the Worked Exemplar page.

- **Files:** `media/final-project/fall-2025-example-{1..4}-<topic>.pdf` (violent crime by region; poverty and murder rates; suicide in West Germany; murders by region). `media/` is already under `resources:`, so `_quarto.yml` did not change.
- **Page:** `final-project-exemplar.qmd` gained a tip callout near the top and a closing section, `# Student examples from Fall 2025 {#student-examples}`: a four-row table (link, question, data, pages) and a warning callout. `final-project.qmd`'s "done well" tip links to the new anchor.
- **Scott's framing, keep it:** high scores, not perfect, but for the most part they covered all the bases expected. No per-report critique was written; none was asked for.
- **The warning callout is there because all four reports are frequentist only**, and this year's final model must be in both traditions. It also restates the data rule (data options page or cleared first) and 3 to 5 pages (one report runs 6). **Scott approved keeping it (Oct 13); do not remove it when adding or swapping examples.**
- **This is the one sanctioned exception to the no-student-work rule.** The conditions, which any future example must meet before it is committed (the repo is public and git history is permanent):
  - Scott redacted it himself and asked for it to be posted.
  - No name in the text layer (`pdftotext file.pdf - | grep -i <name>`), none in the metadata (`pdfinfo`), no embedded files (`pdfdetach -list`), and every page looked at.
  - **The filename is neutral.** One of the four arrived with the student's name in its filename; it was renamed before it entered the repo. Canvas downloads carry names in filenames, so check every time.
  - Current-semester work is never posted.
- **GOTCHA, confirmed again:** editing the exemplar re-ran its `brm()` chunk (about 2 minutes on the `s.mourtgos` Mac). The frozen output was diffed against HEAD and differs only by the added lines; every model number is unchanged.
- **Verification:** both pages rendered one at a time; all four PDF links return 200 with the right sizes on the local preview; both privacy checks clean; no conflict copies; no em or en dashes on any added line; no student name anywhere in the repo or `_site`.

## STATUS: Midterm week pass (October 11, 2026) COMPLETE ✅

Scott's calls, two days before the midterm. Exam-side detail is in `_private/notes/MIDTERM-REVIEW-NEEDED.md`; the exam is approved.

- **Exam mechanics (Scott's rules).** The exam is one `.R` script. Its Setup block (packages, `source()` and `read_csv()` lines from this site, check lines, a backup `save()`) is run together at the start of class with the internet on; then the internet goes off. Any code beyond the study guide's "R you should know cold" list is given in the script. `midterm.qmd` and the review slides in `slides/week-10-correlation.qmd` now say this; the old "`bayes.R` is in the exam folder" and "`source(\"bayes.R\")`" lines are gone.
- **The exam depends on three live URLs:** `R/bayes.R`, `data/chicago-crimes-2025.csv`, `data/toronto-arrests.csv`. Do not rename or change them before Oct 13 (the key's numbers were read from these exact files).
- **No time-of-day (decimal hour) outcomes in anything graded** (Scott, Oct 11: it "really messed with them"). The exam's Part 4 is age by Held vs Released in the Toronto arrests data.
- **Project Checkpoint 1 moved** (Scott did not assign it with Homework 8). It is now due with Checkpoint 2 on Sun Oct 18, both on `weeks/week-09.qmd`, with the `brms` install check and the "email me the error" line kept. Changed to match: `homework/hw-10.qmd` (Part 3 replaced by a "has moved" note; title no longer mentions the checkpoint), `weeks/week-10.qmd`, the deck's closing slide, `final-project.qmd` (timeline row), `schedule.qmd`, `syllabus.qmd` (Sessions 8 and 9 lines and the grading-table row), `homework/hw-11.qmd` (back-reference).
- **Verification:** nine pages rendered one at a time, exit 0; the re-executed deck and syllabus changed only on the edited lines (freeze diff); overflow audit v3 on the Session 8 deck 0 of 53, twice, after one new line was shortened (it had pushed "Part 5: Which Sentence" 13px over); both privacy checks clean; no conflict copies; no em or en dashes on any added line.

## STATUS: Session 8 rebuild + 12-session calendar (September 29, 2026) COMPLETE ✅

Scott's call (Sep 28 to 29): ANOVA out; correlation moves up to Session 8 with midterm review; Nov 17 lost to travel. New calendar and deadlines are in `_private/notes/CHANGES-calendar-2026.md`; per-file detail in `CHANGES-week-08.md`, `CHANGES-week-11.md`, `CHANGES-week-12.md`; the midterm in `MIDTERM-REVIEW-NEEDED.md`.

- **Filenames kept** (Canvas links, no redirects): `*-10` = Session 8, `*-11` = Session 10, `*-12` = Session 11, `week-13` = Session 12. CONVENTIONS.md has the map. All `*-08` ANOVA files and their `_freeze/` are deleted (and cleaned off gh-pages).
- **Calendar:** one line in `syllabus.qmd` (`ymd("2026-11-17")` in `not_here_dates`); `project_due` stays Sun Nov 29. Due dates in the outline are computed.
- **Session 8:** correlation (frequentist only: `cor()`, `cor.test()`, Spearman, ecological fallacy) + a midterm-review section in the same deck (one practice problem per exam part, different data). Lab 8 in the recipe style (neighborhoods, then an honest null on officers tenure vs job satisfaction; the burnout-999 task is gone). HW 8 = correlation + Checkpoint 1. Instructor files: `keys/lab-08-key.R`, `class-aids/session-08-your-turn-code.R`.
- **Midterm:** Part 6 = correlation on `USArrests`; Q14 = `prop.test()` + `bayes_prop_test()` on Violent vs Property arrests; `bayes.R` ships in the exam bundle (no internet). Study guide rewritten. **Superseded Oct 11, 2026:** no bundle; the exam's Setup block loads from this site with the internet on, and Scott approved the exam (see STATUS: Midterm week pass).
- **Checkpoint 2** lives on `weeks/week-09.qmd` (due Sun Oct 18) and includes installing brms and one `brm(mpg ~ wt, data = mtcars, chains = 1, iter = 500)` test fit, so toolchain failures surface before Oct 20.
- **Regression (S10) now onboards brms** from scratch (two new slides; lab/demo notes). **Logistic (S11)** carries the code clinic and order draw. Exit Tickets removed from both labs.
- **Verification:** every Session 8 number computed inline at render; midterm key and lab keys run twice with identical output; overflow audit v3 on the S8 deck 0 of 53 after trims.
- **Open for Scott:** ~~approve the revised midterm~~ (approved Oct 11, 2026); `keys/hw-12-key.qmd` "Bayesian option (equally full credit)" conflicts with hw-12/final-project requiring both traditions; the syllabus still has ~30 older em/en dashes in lines this pass did not otherwise touch.

## STATUS: Session 7 rebuild (September 28, 2026) COMPLETE ✅ — shipped live

Scott's direction the night before Session 7 (full itemization in
`_private/notes/CHANGES-week-07.md`, Sep 28 section). **Session 7 is now "Applied Workshop: Real
Questions, Real Tests":** worked examples of real CJ tests using only Sessions 1–6 tools, then a
tour of what data is out there. The messy-file import/tidy pipeline, `ttestBF()`, `read_excel()`,
`across()`/`pivot_longer()`, and the Exit Ticket are all gone from Session 7.

- **The recipe** (used in deck, lab, demo): question (two groups + outcome; yes/no → `prop.test()` +
  `bayes_prop_test()`, number → `t.test()`) → count or describe → test → say it (the sentence, the
  size in real units, one thing the test cannot tell you).
- **Lecture examples:** Rossi financial aid (randomized; p = 0.063, Bayes 0.97; the `t.test(prio ~ fin)`
  randomization check was cut at Scott's request), Toronto release by employment (18 points, 10 among `checks == 0`),
  Chicago areas income by `high_violence` (`t.test`, $25k–$47k), WaPo body cameras by period
  (12% → 22%). **Lab 7:** COMPAS High vs Low (walkthrough) and Minneapolis searches suspicious vs
  traffic + WaPo age by crisis (Your Turn). Key: `_private/keys/lab-07-key.R`.
- **No race comparisons anywhere in Session 7** (Scott's call). The menu's variable lists do name
  each file's race column.
- **New page `project-data.qmd` ("Final-Project Data Options")**, in the navbar under Final
  Project: Rossi, Toronto arrests, Minneapolis stops, WaPo shootings, COMPAS, GSS 2024 CJ items,
  UScrime, USArrests. **Eligibility rule (Scott, Sep 28):** any menu dataset, including those
  worked in class, with the student's own question; course practice datasets stay ineligible,
  **including the Chicago file used in Example 3** (stated in the deck's "What's Eligible" slide,
  hw-07, and the options page, after Scott caught the first deck saying "including tonight's").
- **New data** built by `R/build-week07-data.R`: `rossi`, `toronto-arrests`, `mpls-stops`,
  `uscrime`, `usarrests`, `gss-2024-cj` (CSV copies; GSS from the colleague's `GSS2024.dta` via
  haven). WaPo and COMPAS are read from their own GitHub URLs, **not rehosted** (licensing). **WaPo
  is a live repo** (10,430 rows through 2024-12-31 as of Sep 28); if it grows, the deck, demo, lab,
  and key numbers drift.
- **HW 7 = explore two datasets, choose one.** No R4DS (the thread ended with HW 6); no test on
  their own data. Grading guide rewritten (`_private/keys/hw-07-key.qmd`).
- **GOTCHA — `quarto publish` never deletes files from gh-pages.** Renamed or dropped figures
  linger until removed through a worktree (`git worktree add ... origin/gh-pages`, `git rm`,
  push). Run the `comm -23` audit after every publish that drops a file.
- **GOTCHA — editing any page with brms chunks re-executes them under `freeze: auto`.** The
  exemplar's one-sentence edit re-ran its model (identical results with the fixed seed); the
  Week 8 deck's stale recap line was deliberately left for the Session 8 pass for this reason.
- Verification: build script row counts; lab and demo code run end to end locally, then
  rendered against the live URLs; every typed number read against output; forbidden-term,
  dash, and race-comparison greps clean on the new files; overflow audit v3 clean twice (46
  slides); privacy checks clean after the `_quarto.yml` change; `comm -23` clean.

- **Later the same evening (Scott's review):** Rossi randomization check removed; Bayesian
  output shown for both Toronto comparisons and `prop.test()` for body cameras; **one plotly
  animation per lecture example** (null-world histogram for Rossi, shrinking gap for Toronto,
  77 areas splitting for Chicago, year-by-year bars for body cameras), `echo: false` in the deck
  and `code-fold: true` on the demo; the Chicago file's ineligibility stated everywhere; no
  ANOVA reading. Deck 56 slides, audit clean.
- **Later that night: "Where Is Zero?" explorers replace the Rossi and Toronto animations**
  (Scott: those two did not explain the tests; the Chicago dots and body-camera bars stay as
  description). **Reusable for any later two-group week:** `widgets/gap-explorer.js` + `.css`
  (published via `resources:`), driven by `R/gap-explorer.R`: `ge_prop()` / `ge_mean()` build a
  comparison from the real `prop.test()` / `t.test()` (+ `bayes_prop_test()`) output, and `ge_widget()`
  writes the div in an `output: asis` chunk. Pages load the CSS and JS with `include-in-header` /
  `include-after-body` `text:` entries. Four concepts per widget: rerun the study, arrows between
  groups, is zero plausible, more-data dial. Spread comes from R's interval, so the widget's
  interval and zero verdict match R exactly. Detail in CHANGES-week-07 (night section).
  - **Concept 3 is "the zero world" (revised the same night).** The first version swept a curve
    across every candidate true gap, and Scott could not tell why the curve kept moving. Now one
    fixed curve: where studies like ours would land if there were truly no difference, its middle
    95% shaded green, then our result dropped on it (Step or Play; three stages). Inside the green
    ⇔ R's interval contains zero. The number-line range always spans ±3 se around zero so the curve fits.
    **Design lesson for later animations: a fixed reference picture beats a moving sweep.**
  - Concept 1's blue bar shows the long-run middle 95% (= R's interval), not the percentile of
    the 500 simulated reruns, which landed at −16.1 to −0.1 for Rossi in testing: the wrong side of zero.
  - Text is scaled 1.45× inside reveal slides and 1.3× on web pages (`this.fs` in the JS). Default
    concepts: Rossi 1, Toronto 2 (Everyone / No record only toggle), Chicago 2, body cameras 4.
  - Verified all 4 concepts × 4 examples in the browser; zero plausible only for Rossi; overflow
    audit clean (57 slides), including every widget forced to its longest end-of-run caption.
- **DECISION (Scott, Sep 28): ANOVA is removed from the course. Session 8 becomes more worked
  examples plus midterm review.** Not yet built. See the TODO: Session 8 was also the brms
  onboarding session, which later sessions depend on.

**Now stale elsewhere, to fix in their own weeks:** `slides/week-08-anova.qmd:49` (S7 recap) and
`:363`; `labs/lab-12-logistic.qmd:143,150,171` ("Lab 7's lubridate moves," "Lab 7 found…"); the
midterm (covers S1–8); `weeks/week-06.qmd:53-54` and the S6 deck's closing slide ("selection due
at Session 7," messy-data pipeline) are history.

## STATUS: Session 6 rebuild (September 21, 2026) COMPLETE ✅ — shipped live

Scott's review the night before Session 6. Full itemization in
`_private/notes/CHANGES-week-06.md` (two Sep 21 sections: lecture, then everything else).

- **No Bayes factors, no BayesFactor package, no Cohen's d in Session 6.** The Bayesian
  half is the posterior and the credible interval only, from one course function:
  **`bayes_prop_test()` in `R/bayes.R`**, called exactly like `prop.test()` with an
  optional `prior = c(yes, no)` written as imaginary prior cases. Students load it with
  `source("https://smourtgos.github.io/crju705/R/bayes.R")`; nothing to install. It is
  published through `resources:` in `_quarto.yml` (that one file, not `R/setup.R`). Exact
  beta posteriors; the difference uses 100,000 draws with a seed fixed inside the function
  and the caller's RNG restored, so every student's numbers match the slides and keys. It
  never prints a flat 0 or 1 probability.
- **New real-data question, in percent:** among violent crimes, domestic 19.7% (740 of
  3,749) vs not 13.2% (714 of 5,399), read Domestic minus Not domestic. The time-of-day
  example is gone from Session 6 (decimal hours confused students badly).
- **Recidivism prior in plain words:** "about 60%, held as firmly as if we had watched 10
  people, 6 reoffended and 4 did not" = `prior = c(6, 4)`. 0.91 with it, 0.92 without.
- "Bootstrap" is "repeated sampling" everywhere; the thesis sentence and every "collision"
  are gone; the deck's three simulation figures are `echo: false` (code is on the demo).
- **Lab 6 is `labs/lab-06-testing.qmd`** (officers.csv, PTSD screen by gender, then by
  facility; both tests, a prior, and the p-value line of `t.test()`). The joins lab is
  deleted, which closes the old "Lab 6 has no reading behind it" TODO. **No Exit Ticket**
  (see CONVENTIONS).
- **hw-06 Part 3 mirrors Lab 6 on crash-ak.csv** (anyone hurt 62.5% vs 46.6%; fatal 6.1% vs
  2.5%; a pretend DUI-court pilot with `prior = c(9, 11)`, p = 0.13 vs 0.93; "how big, in
  real units"). **R4DS S6→S7 is Ch. 17 (Dates and times):** 17.2.5 #1, 17.2.5 #3
  (lubridate half, d1–d5), 17.3.4 #5 (starter given; Saturday), 17.4.4 #2 (2015 half),
  quoted from the live page Sep 21. The R4DS thread now runs through Problem Set 6.
- **GOTCHA — pages that `source()` the public URL cannot render until that file is live.**
  Publish order used: render everything that does not load it, publish `--no-render`, wait
  for the URL to return 200, render the lab/demo/practice, publish again. Only matters when
  `R/bayes.R` is new or changed.
- **GOTCHA — `here::here()` from `_private/` resolves to `crju705-private/`, not the repo**
  (the symlink's real path). `hw-06-key.qmd` sources the public URL with a relative-path
  fallback (`../../crju705-site.nosync/R/bayes.R`).
- Verification: every typed number read against rendered output (deck, demo, lab, key,
  practice); forbidden-term grep clean (the only "bootstrap" hits in the built deck are
  Quarto's own JS); overflow audit v3 clean twice (48 slides); privacy checks clean after
  the `_quarto.yml` change; `comm -23` audit found the old joins page and seven stale
  figures on gh-pages, removed through a worktree; live deck and lab are byte-identical to
  the verified local build.

- **Instructor-only companions, in `../crju705-private/` (not in git):** `keys/lab-06-key.R`
  (Lab 6 Your Turn worked, with "watch for" lists; North 16 of 67 vs Central 16 of 84, p = 0.60,
  probability North higher 0.77) and `class-aids/session-06-ci-recap.R`, the Session 6 opener:
  `make_recap()` animates how two groups' repeated samples become one pile of gaps, where the
  middle 95% comes from, and where zero falls (one story with zero outside, one with zero
  inside). It writes a GIF, an MP4, and a PDF flipbook per story. macOS Preview does not play
  GIFs; use the MP4 or a browser. Detail in the umbrella `Fall/PROJECT_NOTES.md`.

**Now stale elsewhere, to fix in their own weeks:** `labs/lab-07-workshop.qmd` and
`demos/demo-07-workshop.qmd` run `ttestBF()` (**before Sep 29**); Labs 7–8 Exit Ticket;
`slides/week-08-anova.qmd:363` and `demos/demo-08-anova.qmd:227` ("`ttestBF()` (S6)");
Session 10's deck, lab, practice, demo, key, and `weeks/week-10.qmd:37` ("Session 6's
scale," "the Bayes factor lets you say so"); `resources.qmd:45` and the Session 1 deck
(BayesFactor in the install line); the midterm, its key, and `midterm.qmd` (test
`ttestBF()` and the BF scale; Scott: adjust later). No Bayesian answer for a difference in
*means* exists before Session 8's brms.

## STATUS: Session 6 alignment + `.nosync` rename (September 14, 2026, later the same night) COMPLETE ✅ — shipped live

Two follow-ups Scott asked for after the Session 5 pass, plus one consequence. (1) **The
repo is now `crju705-site.nosync`**, which takes it out of iCloud Drive sync; see the
publishing gotcha and the closed TODO. Because that also stopped `_private/` from
reaching the other Mac, **`_private/` was moved to `../crju705-private/` (synced) and
replaced in the repo by a committed symlink**; `quarto inspect` confirms none of the 72
render inputs are under it, and the privacy checks still pass. (2) **Session 6 matches Session 5**: `vp`
carries the factor line, the deck reads Violent minus Property everywhere (t =
2.61), times are clock times and minutes, "Two Threads, One Course" became "How
Today Works," and the closing slide no longer credits an R4DS reading students did
not do. The demo mirrors it; hw-06 hands students the Domestic-first factor line
and its key grades a direction *check* instead of a FALSE − TRUE trap; practice-06
stops teaching the alphabetical flip. Audit v3 clean (48 slides). Itemized in
`_private/notes/CHANGES-week-06.md`. Lab 6 and the week-06 hub's joins lines are
deliberately untouched.

## STATUS: Session 5 pass (September 14, 2026) COMPLETE ✅ — shipped live

Shipped the night before Session 5 from Scott's review of the deck and lab. Full
itemized log in `_private/notes/CHANGES-week-05.md` (the September 14 section);
the short version:

- **Deck.** The Snow map's "77 deaths within r = 1" label came off the dots (the
  count is in the subtitle; the Broad St pump is a gold triangle, no label box at
  all). The "In Practice" slide no longer ends in a stage direction; three new
  figure slides run the 100-intervals demonstration a second time (no truth line,
  then the truth line, then two researchers side by side), with a local
  `set.seed(1854)`. "Sample Size Buys Precision" kept its table and gained a
  pointrange plot. The two-group section reads **Violent minus Property** start to
  finish via `factor(levels = ...)` (its own slide, "One Extra Line: Who Comes
  First"), times are clock times and minutes, and two new `patchwork` figures show
  what "does not cross zero" looks like (Violent vs Property) and what crossing
  looks like (violent crimes, arrest vs no arrest: CI −40 to +9 minutes, p = 0.22),
  followed by that t-test in full. 40 content slides plus 4 section dividers (47 in
  reveal's count, with the title slide and two `output-location: slide` outputs);
  audit v3 clean after `{.smaller}` on the precision slide and on "A Real
  Question," plus the split above.
- **Lab 5** simplified again: `count()` then `prop.test(42, 192)` with the numbers
  typed, full `t.test()` output read from the bottom up, no `$conf.int`, no
  `nrow()`, a *given* factor line so the interval reads Positive minus Negative, and
  a Your Turn that repeats the walkthrough on `rank` and `job_satisfaction`. **The
  deliverable is the Your Turn script** with four reflection comments at the
  bottom (Scott's call; the Exit-Ticket-only submissions in Week 4 were the trigger).
- **hw-05** cut to what lecture and lab cover: the date-parsing Part 1 and the
  bootstrap Part 5 are gone; the groups are labeled in words with a given
  `if_else()` line (alphabetical order already puts Intoxicated first); the t-test
  reads +0.33 to +0.45 injuries with a direction *check* against the group means;
  `prop.test(1545, 20000)`. Key rewritten to match; nothing in the homework is
  random any more.
- **R4DS S5→S6 is Ch. 16 (Factors)**, changed in the hw, both hubs, the deck's
  read-ahead line, `schedule.qmd`, `syllabus.qmd`, and `weeks/week-07.qmd`.
- Every typed number was recomputed in a fresh session and re-read on the rendered
  pages. Removing the deck's `ggrepel` layer shifted the RNG stream by two draws,
  and every typed sample number (14.8%, 10.8–20.0%, "12% and 21%", 97 of 100)
  survived; the deck and demo now produce identical outputs.

## STATUS: Session 4 rebalance (September 7, 2026) COMPLETE ✅ — shipped live

Shipped the night before Session 4, all committed, pushed, published, Pages-build-confirmed,
and verified on the live pages. Driver: **the lecture/lab split** (see Standing
decision-records). Grading Weeks 1–3 showed students who have never coded getting
discouraged by the coding load in lecture; Week 3 went better when the lecture stayed
conceptual and the code happened in the in-class exercise.

- **The Session 4 drug-test slide was rewritten, and it carried a real error.** It said
  "2% of tested drivers actually carry" with no object and never named what the test
  detects. It also computed `P(carrying | +)` ≈ 29% and then said "the courtroom cares
  about `P(clean | +)`" — the complement, not the same quantity.
  Both fixed, arithmetic re-verified (980 clean × 5% = 49 false alarms; 69 positives;
  20/69 = 29%; 49/69 = 71% wrong). Retitled off "(Session 3 Redux)": Session 3's worked
  example was **Ianfluenza**, a disease, at 1% / .90 / .95 → 15%, so students never saw
  these numbers there.
- **Labs 4 and 5 replaced, and renamed.** `lab-04-tidy.qmd` → **`lab-04-sampling.qmd`**
  (build a sampling distribution on `crash-ak.csv`, ending with the CLT on a TRUE/FALSE
  variable) and `lab-05-import.qmd` → **`lab-05-intervals.qmd`** (`prop.test()`, `t.test()`,
  and saying an interval out loud honestly, on `officers.csv`). Both use deliberately
  simple code — `replicate()` rather than the decks' `map_dbl()` + list-column idiom — and
  every task was executed end to end before shipping.
  - Lab 4's CLT task uses `injuries > 0` (47.8%) rather than `intox_any` (7.7%), because at
    np ≈ 48 you actually get a bell curve; at np ≈ 8 you get a lumpy right-skewed histogram
    that undercuts the point.
  - Lab 5 uses `officers.csv` because `hw-05` already runs `prop.test`/`t.test` on the crash
    data and `practice-05` uses `prisoners` + Chicago. Its two-group CI (**−0.77 to +0.26
    hours**) contains zero on purpose: the honest-null sentence is the harder one to teach.
    `officers.csv` has 8 NAs in `ptsd_screen`, filtered in Setup **out loud** rather than
    left to bite mid-task.
- **hw-04 Part 5 cut** (its CLT-on-a-binary task moved into Lab 4, where it is walked
  through), R4DS renumbered Part 6 → Part 5, and **Ch. 7–8 replaced by Ch. 10**. The key's
  Part 5 block was removed and its stale "Parts 4–5 are new for 2026" line corrected.
- **Session 3 trimmed to what was actually assigned** (hw-03 Parts 1–3 + R4DS Ch. 5; Lab 3
  Your Turn 1–3), including a standing contradiction: `syllabus.qmd`, `weeks/week-03.qmd`,
  and the deck all described the graded in-class exercise as the factory-accidents table,
  which is the Lab 3 stretch task that was never run.
- **Session 7's false claims corrected** — its pipeline table credited "Tidy · Session 4"
  and "Import · Session 5" for skills that will no longer be taught. The redesign is still
  open; see the TODO.

**Two defects found by the verification rather than by the request:**

- **`tools/audit-slide-overflow.js` was unreliable and is rewritten (v3).** v2 measured
  immediately after `Reveal.slide()`, so any slide still mid-transition was measured at an
  animated offset — it returned a *different* false positive on each pass over the same
  deck, and sent this session chasing two slides that were fine. v3 forces
  `transition:'none'` and makes every fragment visible before measuring. Repeated runs on
  an unchanged deck now agree exactly. **Re-audit any deck you audited with v2.**
- **`slides/week-03-probability.qmd` "The Dreaded *Adamsitis* Strain of *Ianfluenza*"
  overflowed by 81px** — pre-existing, and live during the Sept 1 session. The Aug 25 audit
  covered only weeks 1, 2, 8, and 12, so week 3 had never been checked. Fixed with
  `{.smaller}`. All four touched decks (3, 4, 5, 7) now audit clean and stable.

Render 72/72 exit 0 (two renames, so the count is unchanged), both privacy checks clean.
Grading-side material for Week 3 lives **outside this repo** in
`../Homework Assignments/Week 3 Work/_grading/`.

## Prior status: First-week-of-teaching pass (August 25, 2026) COMPLETE ✅ — shipped live

The semester is now **running** — Session 1 met Aug 18 and HW 1 came back Aug 24, so from
here changes are being made to a live course with students in it. Three things shipped
Aug 25, all committed, published, Pages-build-confirmed, and verified on the live page:

- **Week-01 swirl lesson list fixed (a real teaching cost, not cosmetic).** The list used
  swirl's own menu numbers as a Markdown ordered list — `1.`–`8.`, then `12.` and `15.` —
  and **Markdown renumbers ordered lists sequentially**, so the live page silently showed
  1–10. Four of thirteen students navigated swirl's menu by number and completed lessons 9
  (Functions) and 10 (lapply and sapply) instead of the assigned 12 (Looking at Data) and
  15 (Base Graphics). Now a **bulleted** list with the swirl number in bold, plus an
  explicit note that lessons 9–11, 13, and 14 are not assigned. A fence-aware scan of every
  `.qmd`/`.md` in the source found **no other non-consecutive ordered lists**; the two decks
  that name the lesson numbers (`slides/week-01-stats-is-awesome.qmd:608`,
  `slides/week-02-descriptives.qmd:35`) write them inline as literal text, which is safe.
- **Week-02 dispersion section reordered** (Scott's call): each "Seeing the Machinery" chart
  now immediately *precedes* its practice slide (raw votes → Practice Range; deviations →
  Practice Deviations; squares → Practice Sum of Squares), and the old "Practice — Variance
  and SD" slide is **split in two around "Standard Deviation, in Words"** — variance before
  it, SD (plus the `var()`/`sd()` built-ins and the n−1 IOU) after. `demos/demo-02` §3 was
  reordered to mirror the arc (chart then numbers at each step, now five named steps). One
  mechanical consequence: `votes1`/`votes2` are now *also* defined hidden (`echo: false`) in
  the Step-1 chunk, because the charts precede the visible definitions on Practice — Range.
- **Slide-overflow audit run for real, and week 8 fixed.** See the TODO entry — the
  local-server problem that blocked it in August is gone.

Grading-side follow-through for the swirl bug (regrade, Canvas announcement, walkthrough
edits) lives **outside this repo** in `../Homework Assignments/Week 1 Homework/_grading/`;
student work never enters this repo or the site. (One sanctioned exception since Oct 13, 2026: redacted prior-year final project reports in `media/final-project/`; conditions in "STATUS: Student examples.")

## Prior status: Fall 2026 delivery pass (August 2026) COMPLETE ✅ — shipped live

Everything below is committed, published, and verified on the live site. Detail lives in
`_private/notes/CHANGES-calendar-2026.md` and the per-week CHANGES files.

- **Calendar rewired to the real Fall 2026 schedule.** Tuesdays 6:00–8:45 pm, Currell 204.
  Blackouts Oct 27 (conference), Nov 3 (election day), Nov 24 (Thanksgiving) leave **13
  teaching Tuesdays against a 14-session design**. `syllabus.qmd`'s engine now walks
  Tuesdays, uses `n_sessions <- length(session_dates)` instead of a hard-coded `[14]`, and
  computes `project_due <- final_day - days(2)` (the old `days(3)` was right for Wednesday
  classes and lands on Saturday for Tuesday ones).
- **Session 13 (project help session) cut**; presentations renumbered into its place
  (`week-14.qmd` → `week-13.qmd` via `git mv`). Its duties folded into **S12's final half
  hour** as a code clinic + presentation-order draw. HW 12 / Checkpoint 4 re-anchored to the
  Sunday *after* S12, since the clinic now precedes the checkpoint rather than following it.
- **All homework moved to Sunday 11:59 pm** (23 occurrences of "before noon Tuesday", which
  only made sense under Wednesday meetings). One title-cased heading survived the first
  sweep because it matched case-sensitively — fixed later; a case-insensitive grep is now clean.
- **ANOVA demoted, not cut** (see the design-decisions note above). Three slides of machinery
  compressed, three of framing added, including a verified `anova(lm())` ≡ `aov()` bridge.
- **R4DS exercises added across S1–S5 and made graded.** Session 1 had *no* R4DS assignment
  at all — every other hub pointed forward correctly, but S1 named only Stanton Ch. 1 while
  S2's "Before class" required R4DS Ch. 1–2.
- **Downloadable syllabus PDF** (13 pp., xelatex) linked from the syllabus page.
- **Syllabus session outline completed.** Eight of the thirteen homework lines were
  incomplete, in five distinct ways (missing R4DS entirely on S2–S5; S6 said "begin scouting"
  when selection is *due* at S7; S7 omitted the formal dataset selection; S10 omitted Stanton
  Ch. 8; S12 omitted both HW 12's different due date and the project deadline).
- **Session 1 slide fixes:** two slides printing 80-character output got `{.smaller}`; the
  chi-squared/ANOVA/correlation preview was rebuilt on real Chicago data (it had run on
  independently simulated columns, so every test was null *by construction* on top of the
  pairings being arbitrary); worked-answer slides added for both Your Turns.

**Verification performed:** clean full renders from an empty `_site` (72/72, exit 0); all
three privacy checks clean; every number on new slides executed rather than asserted; PDF
content checked (13 sessions, correct dates, no "Session 14"); live-site spot-checks after
each publish. **Not performed at ship time: the slide-overflow audit** — it needs a browser console and
the local preview server would not bind in that environment. A static density proxy was used
instead and two slides trimmed. The real audit ran Aug 25, 2026, and week 8's two flagged
slides were fixed the same day (see TODO).

## Prior status: Phase 3 (July 2026 course-review overhaul) COMPLETE ✅

A full pedagogical review (three parallel deep-reads: architecture/student journey, sessions 1–7, sessions 8–14 + assessments) found the teaching strong but flagged: S6 overloaded (all first-half Bayes in one 622-line deck), no grade weights anywhere, a project-deadline contradiction, hubs as bare pointer pages, an assessment envelope lagging the teaching (2025 iris midterm, no rubric weights, no exemplar, no presentation spec), and a set of smaller seams. Everything below was then built/fixed in one pass (per-decision sign-offs from Scott: grade weights 45/25/30, midterm ships a pre-fit brms .rds, final model reported in BOTH traditions, presentations 8 min + 2 Q&A):

- **Bayes thread from week 1**: Bayes' theorem + base-rate screening MOVED from S6 to S3 (S6's Act II is now a 2-slide recap; MCMC demoted to a visible optional appendix; BF scale extended 10–30/30–100/100+ so S10's "extreme" reference resolves); seed slides in S1 ("You Already Think Like a Bayesian"), S4 (base-rate redux), S5 (forbidden-sentence → credible-interval setup); "Two Threads, One Course" bridge slides S2–S6; simulation-verbs aside (S3) + used-before-taught captions (S4/S5); hw-03 gained Part 5 (Bayes counting table) + key; coinflip gif now in media/week-03/.
- **Prior-narrative consistency**: "The Prior We Just Used" beat added to S8; S11/S12 now state the brms defaults + the "say which prior you used" reporting rule (S10 was already the standard).
- **Self-contained infrastructure**: 11 demo walkthrough pages (`demos/`) reproducing every deck's live demos with public-URL data and no instructor-only dependencies; 9 practice banks (`practice/`) with collapsed public solutions; all 14 hubs upgraded (story paragraph, learning objectives, demo/practice links, missed-class pointers, two-threads lines); resources.qmd gained the demos/practice index + a plain-language simulation-verbs reference; CONVENTIONS.md documents the two new file families; `demos/` + `practice/` added to the _quarto.yml render allowlist.
- **Assessment envelope**: syllabus grade-weights table (HW/labs/in-class 45 · midterm 25 · project 30 [report 22 + presentation 8 — split is a DRAFT for Scott]); project deadline reconciled everywhere to Canvas-Sunday; **midterm-2026.R drafted** + worked key + pre-fit `midterm-anova-fit.rds` (see `_private/notes/MIDTERM-REVIEW-NEEDED.md` — now a review checklist); final-project.qmd gained a weighted rubric grid + the 8-min presentation spec + the both-traditions final-model requirement (hw-12 + key updated to match); public worked exemplar (`final-project-exemplar.qmd` + downloadable script) on crash-ak.
- **Accuracy fixes caught during the build**: S2 "Who's Dragging the Mean?" prose credited the Loop but the output shows Fuller Park (fixed); S11 "Watch the Units" said ~6/−0.0006 for a −5.22 coefficient (now ~5/−0.0005). All logged in the CHANGES files.

Every substantive change has a bullet in `_private/notes/CHANGES-week-NN.md` (new "Course-review pass (July 2026)" sections).

**Phase 3 verification & ship (July 21, 2026):** full project render clean (one stale-`.rmarkdown` crash fixed en route — see render gotcha above); sharpened key-leak checks return nothing; `_private/` absent from `_site`; browser overflow audit clean on all 10 touched decks (the only overflows found were in the new material itself — six slides trimmed, plus one edit that had swallowed the "Simulating Probabilities in CJ (2)" heading, caught and restored); every new page's numbers verified by executing the code (demos/practice via Rscript, exemplar's Bayesian twin refit); committed (149 files), pushed, published to gh-pages, Pages build confirmed "built", live spot-checks all 200 (moved gif, demo, practice, exemplar + script, rebuilt decks, grade-weights table, S6 appendix).

## Earlier phases (history, condensed)

- **Phases 1–2 (completed July 2026):** full 14-session course built from the 2025 PowerPoints — decks, labs 2–12, homework + keys, workshop session, project checkpoints 1–4, midterm/help/presentations pages, final-project page, site scaffold, GitHub Pages pipeline, anchor dataset + codebook, media transcoded via macOS `avconvert`. Verified then: render clean, key privacy, labs run top-to-bottom in fresh R sessions, overflow audit clean.
- 2025-material bugs found & fixed during the rebuild: S3 HW conditional/joint wording + key numbering; S8's 2025 key printed a fabricated ANOVA table (claimed F=17.78, actual 72.71); S12's saved 3D logistic widget had a transposed z-matrix (live version regenerated correctly; the RECORDING still shows the old surface — on the TODO).

## TODO when you come back

### Next publish
- **Nothing pending (Nov 27, 2026).** The live site is `main` at `c41c4c2` (gh-pages `a7dd218`). Commits after that touch only these notes, which are not part of the site (the render list is `*.qmd` plus the content folders), so they need no publish.
- [x] **First publish from the `mourtgosstudio` Mac: DONE Nov 9, 2026** (`./publish.sh --dry-run`, then `./publish.sh`; gh-pages `f43fc34`). Step 5 listed the two 1.7.32 `site_libs` files plus five orphaned figures, as expected. **Found and fixed the same night:** under Quarto 1.8.27 the publish step itself removes files the build no longer produces, so step 7 found nothing to commit and `set -e` turned the empty commit into exit 1, leaving a temp worktree registered (`git worktree prune` cleared it). Step 7 now checks `git diff --cached --quiet` first and says "already gone." Under 1.7.32 (the `s.mourtgos` Mac) step 7 still does the deleting.

### Decisions / reviews needed from Scott
- [ ] **(Nov 27, 2026) How presentation order is set for Session 12 (Dec 1).** `final-project.qmd` and `weeks/week-13.qmd` say "Presentation order will be announced before Session 12."
- [ ] **(Nov 27, 2026) Canvas text for the Final Project and HW 11** still needs the Nov 9 changes (frequentist only, no clinic, about 5 minutes) and the three-predictor minimum. Canvas is outside this repo.
- [ ] **(Nov 27, 2026, for next year) Checkpoint wording:** `weeks/week-09.qmd` ("2 or 3 candidate predictors") and `homework/hw-11.qmd` ("2 to 3 predictors") should say "at least 3" to match `final-project.qmd`; `keys/hw-12-key.qmd`'s model answer uses two predictors.
- [ ] **Confirm the semester start/end against USC's official Fall 2026 calendar.** *(Nov 27, 2026: the start is settled by events, since Session 1 met Aug 18; only the Dec 5 end is unconfirmed, and the three PROVISIONAL flags are still on `syllabus.qmd` lines 40 to 42. For next year, set the new dates and drop the flags.)* The meeting pattern and blackouts are now CONFIRMED (Tue 6:00–8:45, Currell 204; out Oct 27 / Nov 3 / Nov 24), but `firstday`, `semester_start`, and `semester_end` in `syllabus.qmd` are still provisional (Aug 18 → Dec 5). Everything recomputes from them. **If the semester starts Aug 25 instead of Aug 18 the course drops to 12 sessions** and something else has to give. Also update the placeholder date language on `final-project.qmd`.
- [x] **Decide on the project deadline vs. Thanksgiving: overtaken by events (Nov 27, 2026);** it stayed Sun Nov 29 on every page. Original item: As computed, the full project is due **Sun Nov 29 — the last day of Thanksgiving break** (`project_due <- final_day - days(2)`, preserving the Canvas-Sunday convention). Students get Nov 17–21 plus the break. Moving it to Sun Nov 22 protects the break but leaves only 5 days after S12. One-line change in `syllabus.qmd` plus prose in `final-project.qmd`.
- [x] **Decide whether to bridge the 3-week S10→S11 gap: MOOT as of Nov 9, 2026.** Nothing was added over the gap; Session 11 (Nov 10) opens by recalling Session 10's plane and equation instead. Original item: Oct 27 and Nov 3 fall back-to-back, so regression (Oct 20) and logistic (Nov 10) sat three weeks apart.
- [ ] **Review the July 2026 course-review pass** — the new "Course-review pass (July 2026)" sections in `_private/notes/CHANGES-week-*.md` itemize every change. Highest-value eyeballs: the rebuilt S3 Bayes act + trimmed S6 (`slides/week-03-probability.qmd`, `week-06-hypothesis-testing.qmd`), the grade-weights table + report/presentation split (`syllabus.qmd` — the 22/8 split of the project 30% is a draft), the rubric grid + presentation spec (`final-project.qmd`), and the exemplar (`final-project-exemplar.qmd`).
- [x] **Approve the drafted midterm: APPROVED Oct 11, 2026** after a further revision (one script, Setup run together with the internet on, Part 4 on the Toronto arrests data; the pre-fit `.rds` was retired Sep 29). The point splits for Q5, Q6, and Q8 in the key are still PROPOSED; Scott deferred them. Original item — `_private/exams/midterm-2026.R` + key + pre-fit `.rds`; `_private/notes/MIDTERM-REVIEW-NEEDED.md` is now the review checklist. (2025 exam stays archived unmodified.)
- [x] **Slide-overflow audit — RUN Aug 25, 2026; week-8 overflows FIXED same day** (browser console reached by serving `_site` with `python3 -m http.server`; the server binds fine now). Weeks 1 and 12 clean; week 2 clean after the dispersion reorder. Week 8's two overflows from the August ANOVA-demotion edits — slide 2 "This Week" (169px over the 700px canvas) and slide 36 "This Workflow Is the Point" (45px over) — trimmed without touching the demotion framing: `{.smaller}` on the opener (no text changed), one-line intro trim on the workflow slide (details in CHANGES-week-08 items 27–28). Re-audit clean: 0 of 47 slides overflow.
- [ ] **Decide about `options(scipen = 999)` in `R/setup.R`.** It prints p-values as `p-value < 0.00000000000000022` and `0.0000000000105` instead of `2.2e-16` / `1.05e-11`. On the Session 1 slide that introduces p-values for the first time that is arguably *harder* to read, not easier. Left alone because the setting is global across every deck, lab, and homework page — changing it is a one-liner but affects everything.
- [x] **(Sep 7, 2026) Decide what Session 7 is now. DONE Sep 28, 2026:** Session 7 is "Real Questions, Real Tests" (worked CJ examples with Sessions 1–6 tools) plus the final-project data menu; see the Sep 28 STATUS section. Original note: It is billed as the session where "the two threads meet," and after the lecture/lab split there is only one thread. Its workshop asks students to import and clean a messy file with no import or tidying instruction anywhere behind it. Tonight only corrected the false claims in the pipeline table and Lab 7's missingness block (see CHANGES-week-07). The redesign is a real decision and S7 is Sep 29, but **decide before Session 6**, because Lab 6 (joins, R4DS Ch. 19) is the next lab that hits the same tension. **(Sep 14, 2026)** Sharper now: Ch. 19 is no longer assigned anywhere (S5→S6 is Ch. 16), so `labs/lab-06-joins.qmd:6` ("assumes you've read Ch. 19") and `weeks/week-06.qmd` lines 3, 19, 30, 40 describe a lab with no reading behind it. Scott chose to leave Lab 6 alone on Sep 14 and decide with this item.
- [x] **(Sep 14, 2026) Repo moved out of iCloud Drive sync — DONE the same night.** The folder was renamed `crju705-site.nosync` (iCloud skips `.nosync` names); a full copy was taken first, git and `_private/` were verified intact afterwards, and the stale worktree registrations (`bold-volhard-1820af`, two `quarto-publish-worktree-*`) were pruned. No `name 2.ext` duplicates appeared in the renders that followed. Both notes files now use the new path. **Keep the purge-and-`git status` habit for one more pass** to confirm the daemon is really gone.
- [x] **(Sep 14, 2026) Session 6 deck brought into line with Session 5 — DONE the same night** (Scott's ask). Factor line, "How Today Works," clock times and minutes, no "alphabetically"; demo, hw-06 + key, and practice-06 fixed for the same contradictions. Detail in `_private/notes/CHANGES-week-06.md` (September 14 section). Lab 6 and the week-06 hub's joins lines are untouched, per the Lab 6 decision above.
- [x] **(Sep 14, 2026) Propagate the lab-deliverable wording: mostly moot.** Labs 6 on have no Exit Ticket (Sep 21 and Sep 29 passes); Labs 2 to 5 still mention one, which is history and harmless (re-checked Nov 27). Original item: Lab 5's "How labs work" and Exit Ticket sections now say to submit the whole Your Turn script with the reflection comments at the bottom. Labs 2–4 and 6–8 still say to submit an Exit Ticket.
- [ ] **(Sep 14, 2026) `practice/practice-05.qmd`** still models `$conf.int`, `sum(x == ...)`, `nrow()`, and the alphabetical-direction language in all five solutions, and its Problem 4 reuses the deck's variable and machinery (CONVENTIONS line 85). Ungraded and public; align when convenient. `midterm.qmd:12` "pivot/join weeks" wording is also slightly off now.
- [ ] **Re-record the 3D logistic walkthrough video, or delete the file.** The slide that played `media/week-12/3d-logistic.mp4` was removed Nov 9, 2026 (it still shows the pre-fix transposed surface); the file is no longer referenced anywhere but still ships through `resources:`. Only matters if Scott wants the recorded tour back.
- [ ] **Confirm the S6 reading** — the hub assigns Scott's own *Police Forum* Bayes article; confirm that's the intended piece.
- [ ] **Optional:** eyeball decks at projector resolution; videos cap at 480px tall with headroom to enlarge. Note the exemplar and practice-12 both analyze crash-ak injury~intoxication (different covariates) — coherent by design, but flag if you'd rather they diverge.

- [x] **DONE Sep 29, 2026 (see STATUS: Session 8 rebuild).** (Sep 28, 2026) Rebuild Session 8 without ANOVA (Scott: "no one does them anymore"; S8 = more worked examples + midterm review). **Before cutting, re-home what S8 carried** (see the Aug 2026 design decision "ANOVA is demoted, not cut"):
  - **brms onboarding:** install, the Stan compile pause, the crossing-0 interval rule. S11's lab and demo depend on it (`labs/lab-11-regression.qmd:114,139`, `demos/demo-11-regression.qmd:262`), and so does the final project's `brm()` requirement.
  - **The midterm's Bayesian half** (pre-fit `.rds`) and its ANOVA content: the midterm covers S1–8.
  - **Project Checkpoint 1** in `hw-08`.
  - Also affected: `slides/week-08-anova.qmd`, `labs/lab-08-anova.qmd`, `demos/demo-08-anova.qmd`, `practice/practice-08.qmd`, `weeks/week-08.qmd`, the `_quarto.yml` nav label, and the syllabus/schedule S8 rows (Stanton Ch. 6). Also check the final-project timeline row "Session 8 HW: Checkpoint 1".

### Standing decision-records (already handled)
- **(Nov 27, 2026) The final project model needs at least three predictors.** Scott's rule, said in class in Session 11 and written into `final-project.qmd` Step 3 on Nov 27. The exemplar's model has four. Checkpoint 4 (graded Nov 27) only noted it, since no page stated it then.
- **(Nov 9, 2026) The final project model is frequentist only.** Scott's call when the Bayesian versions came out of Session 11: `lm()` or `glm()` with 95% confidence intervals; `brm()` is not required (Session 10 still teaches it for regression). Changed in `final-project.qmd` (Step 3, rubric), the exemplar and its script, `hw-12.qmd`, and the HW 11 key. Do not reintroduce a "Bayesian option" in a key without a matching requirement on the assignment page.
- **(Nov 9, 2026) The Session 11 code clinic and the presentation-order draw are cancelled**; presentations are **about 5 minutes + 2 minutes of questions**. How the order is set is still Scott's to decide; every page says "Presentation order will be announced before Session 12."
- **(Nov 9, 2026) Odds ratios are read as "increases (or decreases) the odds by X%"**, never "multiplies the odds by"; no conversion tables. And the robbery model's formula is the plain one (no `0 +`, no `scale()`), with Downtown as the hidden reference zone.
- **(Sep 7, 2026) The lecture/lab split — the biggest structural change since the rebuild.** Scott's call, after grading Weeks 1–3: **lectures teach concepts; the in-class exercise is where code is written, together, step by step, with simple code.** Several students have never coded and a few have never taken a stats class, and the lecture coding load was discouraging them. Demos stay complete, both as student catch-up and as something to throw on screen mid-lecture. Consequences already shipped: Lab 4 became sampling distributions (`lab-04-sampling.qmd`), Lab 5 became confidence intervals (`lab-05-intervals.qmd`), and the "Two Threads, One Course" bridge slides in S4 and S5 became "How Today Works." **This dissolves the wrangling thread.** (Labs 6 and 7 were converted since: Lab 6 became the two-tests lab Sep 21, and Session 7 became worked examples plus the data menu Sep 28.) Do not re-add a wrangling lab without talking to Scott first.
- **(Sep 28, 2026) Session 7 is worked examples plus a data menu, not a pipeline workshop.** Scott's call, answering last year's feedback (more examples, less theory and R). Every example uses only Sessions 1–6 tools and the four-step recipe; no race comparisons; students may use any menu dataset for the project, including those worked in class, with their own question.
- **(Sep 14, 2026) Two-group comparisons state their direction once, with `factor(levels = ...)`, and never flip.** Scott's call: the deck used to bootstrap Violent − Property and then let `t.test()` report Property − Violent alphabetically, explaining the flipped sign. Now the factor line goes in where the data are built (deck, lab, and the homework's given `if_else()` recode, which happens to sort the right way), and `t.test()` output is read from its `mean in group` lines. Known trap: `summarize(.by = )` prints groups in first-appearance order regardless of the factor, so either `arrange()` the table or skip it and read the means off `t.test()`.
- **(Sep 14, 2026) Times in the Chicago hour-of-day examples are clock times and minutes**, never decimal hours ("12:48 pm vs 12:33 pm", "4 to 27 minutes later"). A `clock()` helper formats axes.
- **(Sep 14, 2026) Lab code idiom for intervals: `count()`, read two numbers, type them into `prop.test(x, n)`; one `t.test(y ~ group, data = ...)` line read in full.** No `$conf.int`, `nrow()`, or `sum(x == ...)` in student-facing lab or homework code. `$conf.int` survives only inside the deck's simulation loops.
- **(Sep 14, 2026) The in-class deliverable is the Your Turn script**, with the reflection comments at the bottom, from Lab 5 on. Grading is completion of the Your Turn; the page now says so.
- S11 homework's deliberately honest-null officers model stayed in (flagged for veto, not vetoed).
- **R4DS exercises: graded, not self-check.** Proposed as self-check to avoid disturbing the 45/25/30 weights; Scott overruled. Syllabus grading row and *General Assignment Information* were updated to match, so the graded envelope is consistent.
- **12 sessions since Sep 29, 2026** (ANOVA cut; Nov 17 travel). Before that: **13 sessions, not 14.** The help session was the cut (cheapest — demos and practice banks already cover that ground). Do NOT cut a content session to recover time without re-reading the ANOVA note above.
- Canvas-vs-Blackboard: resolved — site is all-Canvas. (2025-material bug history now lives under "Earlier phases" above.)

### Known conventions/gotchas (all documented in CONVENTIONS.md)
- Publish loop + the GitHub Pages stuck-build check (see "Publishing gotcha" above)
- **Two machines, two channels (since Sep 14, 2026):** the repo is `crju705-site.nosync` and moves only through GitHub (`git pull` first, push before switching); `_private/` is a committed symlink to `../crju705-private/`, which moves only through iCloud and is where `name 2.ext` sync duplicates can still appear. Purge them before trusting a listing. Full workflow in `../PROJECT_NOTES.md`, "Working from two computers."
- **`quarto publish` is copy-over, not sync** — deleted/renamed pages stay live on `gh-pages` until removed by hand (see "Publishing gotcha" above). Prefer `--no-render` to ship a build you actually verified.
  **(Sep 7, 2026 — this may no longer hold.)** Under Quarto 1.8.27, renaming `lab-04-tidy` → `lab-04-sampling` and `lab-05-import` → `lab-05-intervals` removed the old files from `gh-pages` automatically: both old URLs return 404, and a `comm -23` of the branch tree against `_site` showed only `.nojekyll` (which belongs there). `week-14.html` is also gone. So the manual worktree cleanup was not needed this time. **Still run the `comm -23` audit after any rename or deletion** rather than assuming either behavior.
- **Stale figures hide in `_freeze/`, which is git-tracked** — deleting them from `_site` alone does nothing; they come back on the next render
- **PDF pages need `pdf-engine: xelatex`** (the content routinely contains `· – — → ²`), and kableExtra tables need `HOLD_position` or they float away from their text
- `media/` + `data/` must stay in `_quarto.yml` `resources:` (videos silently vanish otherwise)
- Plain `<video>` tags only, never the `{{< video >}}` shortcut
- **Never put a meaningful number in a Markdown ordered list** — Markdown renumbers them sequentially and the real numbers vanish silently (see "Content gotcha" above; it cost four students the wrong swirl lessons in Week 1)
- Slide-density rules + `tools/audit-slide-overflow.js` (v3: measures flow AND visual bottom, with transitions off and every fragment forced visible) before publishing any deck edit. It can be run from this tool's browser pane too: serve `_site`, open the deck, paste the IIFE into `javascript_exec` with a `return` of the results array. **The audit is runnable now:** `python3 -m http.server` in `_site`, open the deck, paste the script in the browser console — the bind problem from the August pass is gone, so there is no excuse for the static-density proxy
- Bayesian stack **as of Nov 9, 2026: `bayes_prop_test()` (S6, S7, midterm Q14) → `brms` in Session 10 only (regression). Session 11 (logistic) and the final project are frequentist only since Nov 9, 2026. Correlation (S8) is frequentist only; `emmeans`, `BayesFactor`, and the `correlation` package are no longer used anywhere.** History: (**S6 changed Sep 21, 2026:** the course function `bayes_prop_test()`, proportions only, replaced BayesFactor there; S7, S10, and the midterm still assume BayesFactor and are not yet reconciled): ~~`BayesFactor` for t-tests (S6)~~ · `brms` + `emmeans` for ANOVA (S8) · `correlation` pkg (S10) · `brms` for regression/logistic (S11/S12) — matches Scott's 2025 workflow and the midterm
- brms chunks: chains=2, iter=2000, seed=705, refresh=0; `freeze: auto` caches them (first render of those decks is slow — don't panic)
