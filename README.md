# Beyond Dynamic Programming — Workshop Slides

An interactive, technically advanced workshop on dynamic programming, built on the
[beamer](https://ctan.org/pkg/beamer) [metropolis theme](https://github.com/matze/mtheme).
The deck takes an audience of strong programmers (competitive-programming and research
backgrounds) from the state-space view of DP through case studies, speed-up techniques, and
Bellman's equations for Markov decision processes.

The slides are designed to be **discursive**: every few slides contain an audience-engagement
element (poll, vote, predict, discuss, or pair), and the case studies ask the room to judge
candidate solutions before the answer is revealed.

## Explore the workshop

- [Read the presenter's guide](WORKSHOP_GUIDE.md) for the lesson outline, audience prompts, and worked
  answers in Markdown. No LaTeX installation is required to read it.
- [View the current deck](presentation_%28usable%29.pdf), [browse the slide source](presentation.tex),
  or [build the PDF](#building).

## Contents

| File                          | Purpose                                                                                                 |
| ------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `presentation.tex`            | Main file to compile. Sets the title and includes the five content files.                               |
| `content-01-foundations.tex`  | Part 1: DP from first principles (state spaces, the DAG view, the recipe), motivated by edit distance.  |
| `content-02-case-studies.tex` | Part 2: three LeetCode case studies with candidate solutions to vote on, including two false positives. |
| `content-03-going-faster.tex` | Part 3: two speed-ups — the convex hull trick and a broken-profile bitmask DP.                         |
| `content-04-beyond.tex`       | Part 4: MDPs, the Bellman equations, value/policy iteration, and asynchronous DP.                       |
| `content-05-closing.tex`      | Part 5: semirings, DP in linear optimisation, the summary, and the appendix.                            |
| `setup-workshop.tex`          | Workshop-specific macros (the `\audience` engagement box, state-space TikZ styles).                     |
| `setup-*.tex`                 | Theme, colour, maths, and plot setup inherited from the template.                                       |
| `WORKSHOP_GUIDE.md`           | Presenter's guide: how each interaction type runs, and a per-slide script with expected answers.        |

The deck has 129 numbered slides plus section dividers and a short appendix (references
and a backup slide). Each slide is a single page: questions sit on their own slides with the
answer on the next one, and spoken material lives in `WORKSHOP_GUIDE.md`. Suggested running time is
about 3 hours with discussion.

## Structure of the workshop

1. **Dynamic Programming 101.** Introduces the notation used throughout the workshop and the
   *state space* of a problem, and shows that when it forms a directed acyclic graph (DAG),
   the problem is solved by dynamic
   programming. Presents a four-step strategy — decompose the problem into a state space, state
   the base case and inductive step, evaluate bottom-up, and reconstruct the solution if needed —
   and reads off complexity as number of states times cost per state. Fully motivated by a single
   example (edit distance).
2. **Is It Dynamic Programming? Case Studies.** Problems that are and are not best solved by DP,
   with suggested solutions the audience judges:
   - *Split Array Largest Sum* — a false positive (DP is correct but inefficient);
   - *Maximum weight independent set on a tree* — a genuine DP;
   - *Minimum Initial Energy to Finish Tasks* — a greedy ordering case study, not a good use of DP.
3. **Going Faster.** Two techniques: changing the recurrence (the convex hull trick) and changing
   the compute order (a DP-plus-bitmask / broken-profile approach).
4. **Beyond Programming Problems.** Reinforcement learning as a Markov decision process, solved via
   the Bellman equations with dynamic programming, and the more advanced topic of asynchronous
   dynamic programming, which relaxes the assumptions of the classical techniques.
5. **Other Places, and What We Learned.** A short linear-optimisation example solved by DP, and a
   closing summary of the workshop.

Throughout, every solution to a DP problem is presented as a **recurrence**, in mathematical form,
never as code.

## Requirements

The canonical build uses **LuaLaTeX** with the [metropolis theme](https://ctan.org/pkg/beamertheme-metropolis),
the packages imported by `presentation.tex`, and the [Fira fonts](https://github.com/mozilla/Fira).
Alternatively, [Tectonic](https://tectonic-typesetting.github.io/book/latest/installation/) can build
the deck without a full LaTeX installation. Tectonic downloads its TeX support files on first use,
so that initial build needs an internet connection.

## Building

Run these commands from the repository root. Both build methods write `presentation.pdf` there;
the tracked `presentation_(usable).pdf` is not overwritten. If you have the frozen earlier version
`presentation_audience.pdf`, leave it unchanged.

### This system: Tectonic

This system has Tectonic, Fira fonts, and `mutool` installed, but does not currently have
`lualatex`. Build and keep the log for checking warnings:

```bash
tectonic --keep-logs presentation.tex
```

Tectonic runs TeX again as needed to settle references. Its output is suitable for verification;
spacing may differ slightly from the canonical LuaLaTeX build. If sharing or committing a
Tectonic-built PDF as the official deck, say how it was built.

### First-time setup on Linux

1. Install [Tectonic](https://tectonic-typesetting.github.io/book/latest/installation/) using the
   method for your platform. A prebuilt binary can be installed without root.
2. Install `curl`, Fontconfig (`fc-cache` and `fc-match`), and MuPDF's `mutool` using your package
   manager. For example, on Debian or Ubuntu: `sudo apt install curl fontconfig mupdf-tools`.
3. Install Fira Sans and Fira Mono as user fonts. This is needed even with Tectonic: without them,
   metropolis may fail or Tectonic may crash when loading the fonts. The following needs no root
   and does not change your current directory:

   ```bash
   (
     set -e
     font_dir="${XDG_DATA_HOME:-$HOME/.local/share}/fonts/fira"
     mkdir -p "$font_dir"
     for style in Light LightItalic Regular Italic Book BookItalic Medium MediumItalic \
                  SemiBold SemiBoldItalic Bold BoldItalic; do
       curl -fsSL "https://github.com/mozilla/Fira/raw/master/otf/FiraSans-$style.otf" \
         -o "$font_dir/FiraSans-$style.otf"
     done
     for style in Regular Medium Bold; do
       curl -fsSL "https://github.com/mozilla/Fira/raw/master/otf/FiraMono-$style.otf" \
         -o "$font_dir/FiraMono-$style.otf"
     done
     fc-cache -f
   )
   ```

   Check that these commands report Fira Sans Light and Fira Mono, respectively. Fontconfig can
   return a fallback font if the requested one is missing, so check the names in the output.

   ```bash
   fc-match 'Fira Sans Light'
   fc-match 'Fira Mono'
   ```

4. Return to the repository root and run `tectonic --keep-logs presentation.tex` as above.

### Canonical LuaLaTeX build

Install a TeX distribution with LuaLaTeX, metropolis, and the packages used by the deck, plus the
Fira fonts described above. From the repository root, run twice so the outline and numbering settle:

```bash
lualatex -interaction=nonstopmode -halt-on-error presentation.tex
lualatex -interaction=nonstopmode -halt-on-error presentation.tex
```

For a TeX Live container, if Docker and the required fonts are available:

```bash
docker run --rm -v "$PWD":/work -w /work texlive/texlive:latest \
  sh -c "lualatex -interaction=nonstopmode -halt-on-error presentation.tex && lualatex -interaction=nonstopmode -halt-on-error presentation.tex"
```

### Check the PDF

After either build, inspect `presentation.log` for errors and `Overfull \hbox` or
`Overfull \vbox` warnings, and fix any overflow. Check the page count and render the slides to
inspect the layouts:

```bash
mutool info presentation.pdf | grep Pages
mkdir -p /tmp/dp-slide-review
mutool draw -q -r 55 -o /tmp/dp-slide-review/page-%03d.png presentation.pdf
```

Open the PNGs or arrange them in contact sheets and inspect them. The current deck has 138 PDF
pages: 129 numbered slides, six unnumbered title/section pages, and three appendix pages. Remove
the review images and build intermediates when finished.

## Customising

- **Title / author.** Edit `\title`, `\author`, `\institute`, and `\date` in `presentation.tex`.
- **Logo.** Edit the `\titlegraphic{...}` line in `presentation.tex` and point it at your
  institution's logo.
- **Colours.** Edit the four colour definitions in [`setup-colors.tex`](setup-colors.tex):

  ```latex
  \definecolor{accent}{HTML}{7EBDC2}    % progress bar and \alert{text}
  \definecolor{bgcolor}{HTML}{FCFCFF}   % slide background
  \definecolor{bgcolorAlt}{HTML}{ECF1FC}% title and box background
  \definecolor{fgcolor}{HTML}{222244}   % text colour
  ```
- **Question boxes.** Each question for the room is an `\audience[<title>]{<question>}` box defined
  in `setup-workshop.tex`, on a slide of its own. The title is optional and should name the topic.

## Notes

- The remarks about the LeetCode problems are from memory of their statements; verify the current
  statements and constraints before presenting if you intend to quote them.
- The recurrences and counterexamples in the deck were checked against brute force before the deck
  was built.
- The `mkbeamerpresentation.sh` helper from the original template copies only `presentation.tex`
  and the `setup-*.tex` files; it does not pick up the `content-*.tex` files added here.

## License

See [`LICENSE`](LICENSE). The template this is based on is a clean-and-simple beamer presentation
template using the metropolis theme.
