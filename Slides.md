There are different approaches to slide compilation depending on the context, so we'll focus on different use cases:

1) You are working on the slide content and want to preview your work
2) You want to compile all slides in a given topic chunk
3) You want to compile every slide in the lecture to update the "all" slideset.

For the sake of clarity, slide hierarchies are denoted as such:

`lecture_XYZ/<topic>/<slide-name>.tex`

## Structure


**Slides** are located at

```
slides/<topic>/<slide-name>.tex
```

where `<slide-name>` starts with `slide-` or `slide01-`

**Figures** are created either manually and live in

```
slides/<topic>/figure_man/
```

or created with an R script in

```
slides/<topic>/rsrc/
```

with the outputs located in

```
slides/<topic>/figure/
```

The script filename should make it obvious which figure it creates, and similarly the filename of the figure should match the script.
The figures should be saved by the script (using e.g. `ggsave()`).

### Important files:

- `tex.mk`: Used as `Makefile` in topic subdirectories. Used to render files for which the source has changed.
  You can try it locally by editing a `.tex` file of a subchapter and then call `make most` in the `slides/<topic>` directory.
- `R.mk`: Analogously, but this attempts to execute all `fig-*.R` scripts to recreate figures.


### Overleaf Integration

#### Figure paths

A general issue arising when using Overleaf and local commands is that on overleaf, figure paths are autocompleted relative to the project root, i.e. `slides/<topic>/figure_man/foo.pdf`, but for local compilation, it is necessary for paths to be relative to the `<slide-name>.tex` file, e.g. `figure_man/foo.pdf`.

There is an [automated workflow](https://github.com/slds-lmu/lecture_service/blob/main/service/.github/workflows/fix-figure-paths.yaml) that checks and corrects for this installed in every lecture repo (ideally) using GitHub Actions.  
It automatically creates a pull request to apply the fixes as needed..



## Working on Content

There is a [lecture_style_guide](https://github.com/slds-lmu/lecture_style_guide) for LaTeX.

- We write slides for beginners: keep it simple, keep it short
- We try to keep slides modular: slidesets should represent about 15-20 minutes of material and be moderately self-contained.
- Don't put code on the slides, the theory is orthogonal to issues of implementation (... in theory..). Code is strictly for exercises/ practice sessions. 
- Compiling the slides should be done via the **Makefile**.
  - Before compiling anything, remove auxiliary files by running `make texclean` from within the corresponding folder.
  - There are basically 3 use cases, for all of which you have the option to compile with or without a right-side **margin**. The margin is added when the slides are to be used in recording a video (the speaker's head will appear there). 
  - Use case 1a: you want to **compile a single** PDF `<SLIDES>.tex`. Run `make <SLIDES>.pdf` (`make <SLIDES>-nomargin.pdf`) to compile with (without) margin.
  - Use case 1b: you want to **copy a single** PDF to `slides-pdf`. Run `make copy F=<SLIDES>.pdf`.
  - Use case 2a: you want to **compile all** PDFs in a folder. Run `make most` (`make most-nomargin`) to compile with (without) margin. 
  - Use case 2b: you want to **copy all** PDFs to `slides-pdf`. Run `make copy-all`.
  - Use case 3: you want to **compile and copy all** PDFs in a folder and update the corresponding files in `slides-pdf`. Run `make all` (`make all-nomargin`) to compile with (without) margin. This will automatically move a copy of the compiled PDFs to the `slides-pdf` directory. The [course website repository](https://github.com/teaching-data-science/intro2ml) links to `slides-pdf`, so make sure you only update the files in there if you want to release them on the website.
  - Note that compiling without margin is handled by creating a temporary file signaling to remove the margin, so make sure to run `make texclean` after compiling for a clean slate. 
  - You can remove all PDFs in a folder with `make clean`.
  - If you use Windows we recommend that you access make via the [Ubuntu bash](https://apps.microsoft.com/store/detail/ubuntu/9PDXGNCFSCZV?hl=en-us&gl=US) (take a look at the installation tips).
- We try to keep a "dependency graph" between slide sets up to date so that it's easier to keep track of
what material needs to be understood before what else. Please do add appropriate `%! includes:`-comments in your slides to keep this up-to-date, see also `attic/slide-dependencies.R` and `slides/slide-dependencies.pdf`.
- We recommend usage of `{tinytex}` (install via `tinytex::install_tinytex()`)
- Use `make install` in the slides folder to automagically install **all** the `R` packages you'll need for the slides, demos and exercises. See also `attic/install.R`

### Title Slide

The title slide is defined by a macro `\titlemeta`, which looks as such:

```latex
\title{Introduction to Machine Learning}

\begin{document}

\titlemeta{% Chunk title (example: CART, Forests, Boosting, ...), can be empty
  CART
  }{% Lecture title  
  Advantages \& Disadvantages
  }{% Relative path  (to slide .tex) to title page image: Can be empty and must not start with slides/
  figure_man/some_figure.pdf
  }{% Learning goals
    \item First learning goal
    \item second learning goal
}
```

This will take the title of the lecture (`\title{...}`) and the arguments of the macro to produce
a title slide with headings as such:

```
Introduction to Machine Learning  

CART  
Advantages & Disadvantages
```

And a figure (left) next to the itemized list of learning goals (right).

Other commands such as `\institute`, `\author` or `\date` are superfluous and ignored.
Command `\lecture` and `\lecturechapter` are used within `\titlemeta`, so they should not be used in the `<slide-name>.tex` file.

### Cite button

The new cite button (as of 2024-05) is called `\citelink` and supersedes the old `\citebutton` command.

In `<slide-name>.tex` files, use `\citelink{BIBREF}`, where `BIRBEF` must(!) be all-caps and a cite-key defined in a `references.bib`.

- Each `lecture_XYZ/slides/<topic>` subfolder has it's own `references.bib`. 
- Since biblatex/biber/latexmk will look for these files in the same directory as the .tex file, this is a hard requirement for now.

The preamble is set up such that package `biblatex` is only loaded if a `references.bib` is detected to avoid spurious errors.   
Note that the `biber` command must be available in `$PATH` / by `latexmk` for this to work.  
This should be the case ofr a normal LaTeX installation, but debugging is hard.

### Layout Helpers

As of early 2025, we introduced several LaTeX helper macros to aid with common layout requirements

- Column layout helpers
  - `\splitV`: Creates two columns, by default with equal widths.
  - `\splitVCentered`: Like `\splitV` but content is vertically centered. This is a dedicated macro as the additional complexity creates possibly undesired effects when used within other environments such as `itemize`.
  - `\splitVCompact`: Like `\splitV`, but allows the specification of both volumn widths to add up to less than 100% of the available width, in which case only the requested space will be used. `\splitV` however will always use the full available width.
  - `\twobytwo`: Creates a quadrant layout with equally-sized quadrants and vertical centering of content
- List helpers for `itemize`
  - `\itemizeS`
  - `\itemizeM`
  - `\itemizeL`
  - `\itemizefill` automatically stretches across the availabel vertical width. Please note that there might be undesirable interactions with other environments, including but not limited to `\splitV` and derivatives.

They can be previewed in the [Demo Lecture PDF](https://slds-lmu.github.io/lecture_debug/lecture_debug/slides/demo/slides-demo-layout.pdf) and with the [the accompanying source LaTeX](https://github.com/slds-lmu/lecture_debug/blob/main/slides/demo/slides-demo-layout.tex).

### Figures

- Figures not produced by us are added to the `figure-man` folder of the respective chapter

- R-files which produce figures should be named `fig-*.R`
  - The basic assumption is that you execute the R-files from the `rsrc` folder
  - These figure producing R-files should save their respective figures to `../figure/`. From the name of the figure it should be clear which R-file produced it.
  - If you create a new plot or change an existing plot, you need to commit your changes of the r-files as well as the corresponding pdf-files. This means in if you create a new plot, you will have to add the pdf-files with `git add -f *.pdf` since pdf-files are ignored in this repo by default.
  - Utility functions used by more than one R-file should be exported to a separate R-file (also located in the respective rsrc folder)
  - Heavy simulations should not be done in the figures producing R-files. Instead, we only load Rdata files which were produced by separate R-files (also located in the rsrc folder)
- If you replace graphics with new files with a different file name, or if you remove slides with graphics in them, then make sure that you remove unused files. To check if there are unused files in a `figure/` or `figure_man/`-folder, do the following:
  1. Make sure you are in the folder that contains the `.tex`-files.
  2. Run `make most`, which re-compiles all `.pdf`-files while creating a log of what files were used.
  3. Run `../../scripts/check_files_used.sh figure unused slides-*.tex` to list all files in the `figure/`-folder that are unused.
  4. Do the same for the `figure_man/`-folder: `../../scripts/check_files_used.sh figure_man unused slides-*.tex`.
  5. Remove the unused files from git. The easiest way to do this is to use `git rm <file>`, but you can also delete the file first and then "add the deletion": `rm <file>` followed by `git add <the file that was deleted>`. You can then commit.
  6. If you find that you deleted a file that should not have been deleted, you can retrieve it from the git history: [through the command line](https://stackoverflow.com/questions/7203515/how-to-find-a-deleted-file-in-the-project-commit-history) or by browsing the GitHub git history.
  

#### `vistool`

[vistool](https://github.com/slds-lmu/vistool) is an R package developed specifically to provide figures for commonly needed contexts to avoid having to re-invent the same simulation / optimization wheel on a regular basis.

Before you start writing code for a figure in a lecture, ask yourself "can I use `vistool` for this?" first.

#### Google Figures

Google Figures are stored in the [G-Drive](https://drive.google.com/drive/folders/1JVlK94X7-h1DNaUo-gxOvIyVZph42iHj)


### Code Snippets

- Please follow this [style guide](https://style.tidyverse.org)
- We write code that is meant to be read/worked on by beginners: 
   - simple and legible is better than complex and elegant
   - add a lot of explanatory comments
   - use base-R as much as possible
   - choose variable names and code designs to maximize legibility and comprehension

### Code Demos

now in `/code-demos`. Originals at [this link](https://github.com/slds-lmu/lecture_intro_to_ml_notebooks)


## Compilation

### Workflows:

- Edit files via Overleaf ("the prof workflow"), ensure changes are synced back to GitHub
  - You can not run Makefiles on Overleaf
  - All slides will be rendered with 16:9 speaker margin by default

- Create a new subchapter for `<topic>`:
  - Create the folder `slides/<topic>`
  - Copy one of the makefiles `Makefile` from another subchapter (e.g. `all`)
     - `slides/<topic>/Makefile` must contain `include ../tex.mk` and nothing else
  - __Note__ that all pdfs in the subchapter directory are ignored. PDFs in the figure folder of a subchapter on the other hand are valid.
- Locally render a subchapter:
  - Change directory into the subchapter
  - Run `make most`
  - __Note__ that a latex distro must be installed (e.g. `texlive-full`, just `texlive` is not enough) and `latexmk`.
    - For debian/ubuntu users call `sudo apt install -y texlive-full latexmk`, but this is needlessly heavy
    - [The service repo at slds-lmu/lecture-service](https://github.com/slds-lmu/lecture_service/tree/main) has instructions to install only needed packages,
      but `make install-tex` inside the service repo should be sufficient, assuming you have a working LaTeX installation via TinyTeX or TeXLive

- Locally render one `.tex` file:
  - Use `latexmk -pdf <slide-name>.tex` or your favorite editor.


- Render all slides in a subchapter with margins: `make most`
- Render all slides in a subchapter without margins: `make most-normargin`

See also the documentation on setting up the `lecture_service` repo, which also aids you in installing R and LaTeX dependencies.

### Using the cli `lecheck`

The included command-line tool in `./inst/lecheck` can be used as well, if symlinked into your `$PATH.  
It is still experimental and features can and will change.

```{sh}
./inst/lecheck --help
```

```sh
# Compile all slides in the 'regularization' topic (in lecture_sl)
lecheck compile -t regularization
```

```sh
# Remove all LaTeX detritus and output PDF from all slides in the lecture.
# Can also use 'sl' as 'lecture_' prefix is trimmed
lecheck clean -l lecture_sl
```

```sh
# Compile a single slide (from i2ml in this case)
lecheck compile -s slides-regu-early-stopping

# Compare against slides in slides-pdf
lecheck compare -s slides-regu-early-stopping
```

Note that `lecheck` can only be run in the `lecture_service` directory which must contain the lecture repos.  

### Compiling the `all` slide

To compile all slides in a lecture in 16:9 and copy them to `slides-pdf`, Using `lecture_sl` as an example

```
lecheck compile -l sl --preclean --pdf-copy
```

This compiles one-by one, emitting errors if they come up. Add `--background` to skip any error reporting and speed up the process.

Afterwards the special `slides/all` slide set containing all slides combined can be compiled manually using the regular `Makefile`:

```
cd lecture_sl/slides/all

make most
```

This does not copy the `lecture_sl.pdf` file to `slides-pdf` yet, but `make all` would.

**Important**: For lectures like I2ML and SL, the `all`-slideset produces a PDF that is too large (>35MB) and breaks Overleaf integration. In these cases the PDF must be moved manually to the Google Drive SLDS folder (e.g. `Teaching/I2ML/slides_website` for I2ML and SL). Create a "view only" public share link to the course website where appropriate (see [here for I2ML and SL](https://github.com/slds-lmu/i2ml/blob/main/content/chapters/00_all/_index.md?plain=1))

Alternatively, to create 4:3 slides (without margin):

```sh
lecheck compile -l sl --preclean --pdf-copy

cd lecture_sl/slides/all
make most-nomargin
```

Please note that this `all` slideset merely aggregates the existing PDFs, so if you want to change the margin setting you have to rerender *all* slides in the lecture (e.g. via `lecheck compile -l i2ml --preclean --no-margin` for all of I2ML)
