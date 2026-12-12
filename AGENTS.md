# AGENTS.md

Guidance for AI agents working on this repository: a beamer (metropolis theme) workshop deck on
dynamic programming. Read this before building or editing the slides.

## What this repo is

- A beamer presentation. `presentation.tex` is the entry point; it sets the title and `\input`s the
  five `content-0*.tex` files and the `setup-*.tex` files.
- The deck is **discursive**: it is driven by the presenter. Audience questions sit on their own
  slides, and everything the presenter *says* lives in `WORKSHOP_GUIDE.md`, not on the slides.
- `presentation_audience.pdf` is a **frozen earlier version** of the deck. Never regenerate, edit, or
  delete it. Its slide numbering does not match the current deck.

## File map

| File | Purpose |
|------|---------|
| `presentation.tex` | Main file. Title/author/date, package list, `\input`s of everything else. |
| `content-01-foundations.tex` | Part 1: DP from first principles (edit distance). |
| `content-02-case-studies.tex` | Part 2: three LeetCode case studies to vote on. |
| `content-03-going-faster.tex` | Part 3: convex hull trick and broken-profile bitmask DP. |
| `content-04-beyond.tex` | Part 4: MDPs, Bellman equations, value/policy/async DP. |
| `content-05-closing.tex` | Part 5: semirings, LP duality, summary, appendix. |
| `setup-workshop.tex` | The `\audience` question box and TikZ state-space styles. |
| `setup-colors.tex`, `setup-beamer.tex`, `setup-math.tex`, `setup-plots.tex` | Theme, colours, maths, plots. |
| `WORKSHOP_GUIDE.md` | Per-slide presenter script. Must be kept in sync with the slides. |
| `README.md` | Human-facing overview. Update the slide count if it changes. |

## Building

The canonical build uses `lualatex` (the theme's default; the Fira fonts are expected):

```bash
lualatex presentation.tex   # run twice so the outline and slide numbering settle
```

If `lualatex` is unavailable, `tectonic` works and needs no root:

```bash
tectonic presentation.tex
```

### Build gotchas learned the hard way

- **`tectonic` + metropolis needs the Fira fonts installed as system fonts**, or it segfaults when the
  theme requests `Fira Sans Light` / the `FiraMono` package. Without root, install them into the user
  font directory and refresh the cache:

  ```bash
  mkdir -p ~/.local/share/fonts/fira && cd ~/.local/share/fonts/fira
  for f in Light LightItalic Regular Italic Book BookItalic Medium MediumItalic \
           SemiBold SemiBoldItalic Bold BoldItalic; do
    curl -sfLO "https://github.com/mozilla/Fira/raw/master/otf/FiraSans-$f.otf"
  done
  for f in Regular Medium Bold; do
    curl -sfLO "https://github.com/mozilla/Fira/raw/master/otf/FiraMono-$f.otf"
  done
  fc-cache -f
  ```

- A `tectonic` build is for verification only; spacing may differ slightly from the canonical
  `lualatex` output. Do not commit a `tectonic`-built PDF as the official one without saying so.
- `.gitignore` ignores `*.pdf` in general but force-includes `presentation.pdf` and
  `presentation_audience.pdf` (lines starting with `!`). Keep those exceptions.

## Verifying a change

Always build after editing, and confirm the result, not just the exit code:

1. Build (see above). Fix any line reported as `error:`.
2. Check the page count: `mutool info presentation.pdf | grep Pages`.
3. Render pages to images and actually look at them — overfull boxes and layout breakage do not
   show up as build errors:

   ```bash
   mutool draw -q -r 55 -o /tmp/p%03d.png presentation.pdf   # one PNG per page
   ```

   For a fast review, tile the PNGs into contact sheets (e.g. with PIL) and inspect those.
4. Treat `Overfull \hbox` / `Overfull \vbox` warnings as real: they mean content overflows the slide.
   A long run of them usually points at one wide table or equation. Widen a column, add `\small`, or
   split the slide.
5. Clean up any scratch files and scratch build directories you created.

## Editing conventions (the deck's house style)

These rules define the current format. Preserve them when adding or changing slides.

- **One idea per slide.** If a slide carries a definition *and* its application, or a theorem *and*
  its proof, split them across slides. Prefer more short slides over one dense slide.
- **Recurrences are written mathematically, never as code.** No code blocks or pseudocode on slides.
- **Questions get their own slide; the answer is on the following slide.** Do not combine a question
  and its answer on one page.
- **No overlays.** Do not use `\pause`, `\uncover<...>`, `\only<...>`, or `\onslide`. Each frame must
  be a single PDF page. (Use a second frame instead of a reveal.)
- **Question boxes use `\audience`** from `setup-workshop.tex`:

  ```latex
  \audience[<short topic title>]{<the question shown to the audience>}
  ```

  - The optional title names the *topic* (e.g. `How many edit scripts?`, `Choose the data structure`).
  - **Never** label the box with the interaction type (`Audience | Discuss`, `Poll`, `Vote`, …). The
    interaction type belongs only in `WORKSHOP_GUIDE.md`; the presenter announces it.
  - If no good topic title exists, omit the argument: `\audience{<question>}`.
- **Spoken material goes in the guide, not on the slide.** If the presenter can say it rather than the
  audience needing to see it, move it to `WORKSHOP_GUIDE.md` as a `Say:` note. Slides keep only
  definitions, recurrences, theorems/proof skeletons the audience must read, tables, figures, and
  questions.
- **Match the existing maths shorthands** defined in `setup-workshop.tex` and `setup-math.tex`
  (e.g. `\cost`, `\indic{...}`, `\Bell`, `\supnorm{...}`, `\ch`, `\gc`) instead of reinventing them.
- **Use `\seprule`** (defined in the setup files) for the horizontal divider inside a frame, as the
  existing slides do.

## Keeping the guide in sync (do not skip this)

`WORKSHOP_GUIDE.md` is numbered by the **footer slide number** of each frame. Any change that adds,
removes, or reorders frames shifts those numbers and **must** be reflected in the guide.

- The title slide and the five `\section` dividers are **unnumbered**; the Outline is slide 1; numbered
  content frames follow. The closing standout slide is counted but prints no number. Appendix frames
  (after `\appendix`) are unnumbered.
- To regenerate the authoritative title/number list after editing, derive it from the frame titles in
  reading order (the Outline is 1, then each `\begin{frame}{...}` increments the counter; `\section`
  and `\appendix` do not). Cross-check against the compiled PDF before trusting it.
- When you move prose off a slide, add it to that slide's entry in the guide so nothing is lost.
- Update the guide's totals (slide count, question-slide list, per-part time budget) and the slide
  count in `README.md` if they change.

## Content accuracy

- The LeetCode problem remarks (410, 337, 198, 1665) are from memory; verify current statements before
  quoting constraints.
- Recurrences and counterexamples in the deck were checked against brute force. If you add or change a
  recurrence or a counterexample, verify it (a small script is fine) before committing.
