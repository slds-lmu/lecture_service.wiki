Here we focus on technical details relevant for slide compilation.  

There are different approaches to slide compilation depending on the context, so we'll focus on different use cases:

1) You are working on the slide content and want to preview your work
2) You want to compile all slides in a given chapter chunk
3) You want to compile every slide in the lecture to update the "all" slideset.

For the sake of clarity, slide hierarchies are denoted as such:

`lecture_XYZ/slides/<chapter>/<slide-name>.tex`

In general, slides _can_ be worked on on Overleaf where compilation is trivial, but this documentation focuses on local compilation.

## Prerequisites

- In general we assume a Linux (mostly Ubuntu)
- If you use Windows we recommend that you access make via the [Ubuntu bash](https://apps.microsoft.com/store/detail/ubuntu/9PDXGNCFSCZV?hl=en-us&gl=US) (take a look at the installation tips)


1. Install LaTeX. We recommend using [TinyTeX](https://yihui.org/tinytex/) to manage TeX Live, as it is easy and reliable, and you are independent from whatever your OS package manager offers.

Install it in R:

```r
install.packages("tinytex")
tinytex::install_tinytex()
```

```{=html}
> [!CAUTION]  
> The LaTeX version expected by out setup is currently **TeX Live 2024** for slides to compile correctly, and to avoid painful updating issues in the long run we will try to continuously maintain compatibility with the latest TeX Live version.
> You can check this in the terminal of Linux/macOS/WSL with `tlmgr --version`
```

```
tlmgr revision 71331 (2024-05-24 09:30:36 +0200)
tlmgr using installation: <some path>/TinyTeX
TeX Live (https://tug.org/texlive) version 2024
```

2. Install LaTeX dependencies using the [lecture_service](https://github.com/slds-lmu/lecture_service/wiki/lecture_service) service repo
Follow setup instructions on that wiki page.

3. Once completed, we assume the following directory structure:

```
lecture_service
├── lecture_advml
├── lecture_i2ml
├── lecture_sl
├── [...]
├── Makefile
├── R
├── scripts
├── service
└── [...]
```

## Compilation Strategies

There are essentially two ways of compiling slides: 

- The Makefile with each `lecture_XYZ/slides/<chapter>/` directory
- The new [`lecheck`](https://github.com/slds-lmu/lecture_service/wiki/lecheck-cli) command-line tool provided in the [lecture_service](https://github.com/slds-lmu/lecture_service/wiki/lecture_service) package.
  - Pros
    - Can be used for an an entire lecture, a chapter, or a single `.tex` file with one command
    - Less verbose output, only shows one line per file and whether it compiled or not
    - If there's an error it tries to extract the salient error message from the log file
  - Cons
    - Still experimental
    - Must be used from specific location (`lecture_service`)
    - Can not compile the `lecture_XYZ/all/` slide yet

As of early 2025, both are valid, but to reduce duplication we may prefer one way in the future.

- Slides by default are compiled in 16:9 with a margin on the right
- Both systems allow compiling without this margin, but in either case this is controlled using an empty `speakermargin.tex` file which the compilation mechanism creates or removes as needed

### Using a `Makefile`

- A `lecture_XYZ/slides/tex.mk` file used is symlinked as `Makefile` in all chapter subdirectories 
- Used to render files for which the source has changed
- Common workflows: 
  - Iteration: Edit `.tex` file of a chunk and then call `make slides` in the `slides/<chapter>` directory
  - Release: `make release` to compile slides and literature list and copy PDFs to `/slides-pdf/`

Running `make` will produce the list of currently supported make targets:

```sh
╔═════════════════════════════════════╗
║       Rendering Slides              ║
╚═════════════════════════════════════╝
slides             : Renders slides to PDF (basic compilation)
slides-nomargin    : Renders 4:3 slides with -nomargin.pdf suffix

  ════ Docker options (for all compilation targets) ════
  DOCKER=true      : Use Docker for LaTeX compilation instead of local installation
  TLYEAR=<year>    : Specify TeXLive year (default: 2024, or use 'latest')
                     Example: make slides DOCKER=true TLYEAR=2023

╔═════════════════════════════════════╗
║       Copying to /slides-pdf/       ║
╚═════════════════════════════════════╝
release            : Runs texclean, renders slides and literature, copies to /slides-pdf/, and texclean again
copy               : Copies PDF files to /slides-pdf/

╔═════════════════════════════════════╗
║       Utilities                     ║
╚═════════════════════════════════════╝
texclean           : Deletes all LaTeX build artifacts (.log, .aux, .nav, .synctex, ...)
clean              : Runs texclean and deletes all rendered slides
pax                : Runs pdfannotextractor.pl (pax) to store hyperlinks etc. in .pax files for later use
literature         : Generates chapter-literature-CHAPTERNAME.pdf from references.bib
```

- Individual slides can be compiled with `make <slide-name>.pdf` or `make <slide-name>-nomargin.pdf`
- Note that compiling without margin is handled by creating a temporary file signaling to remove the margin, so make sure to run `make texclean` after compiling for a clean slate. 

#### Compiling with Docker

You will need to [install Docker](https://docs.docker.com/engine/install/) or an equivalent container runtime (like [OrbStack](https://orbstack.dev/))

- For the make commands, set variable `DOCKER=true` to use our predefined Docker image with a fixed TeXLive version
- `make slides DOCKER=true`
- `make slides DOCKER=true TLYEAR=2023` to explicitly use the TL version of that year
- Docker images are from [islandoftex](https://gitlab.com/islandoftex/images/texlive)
- General idea: Use last year's TL version as that is assumed to be stable, avoid getting surprised by TL update early in the year

### Using the cli  [`lecheck`](https://github.com/slds-lmu/lecture_service/wiki/lecheck-cli)

This interface is R-based and targeted more towards the "DevOps person" rather than people working on individual lectures

## Compiling the `lecture_XYZ.pdf` file with all slides

First compile all slides in a lecture in 16:9 and copy them to `slides-pdf`, Using `lecture_sl` as an example

```
lecheck compile -l sl --preclean --pdf-copy
```

This compiles one-by one, emitting errors if they come up. Add `--background` to skip any error reporting and speed up the process.

(Alternatively by run `make slides` in each chapter subfolder.)

Afterwards the special `slides/all` slide set containing all slides combined can be compiled manually using the regular `Makefile`:

```
cd lecture_sl/slides/all

make slides
```

This does not copy the `lecture_sl.pdf` file to `slides-pdf` yet, but `make release` would.

**Important**: For lectures like I2ML and SL, the `all`-slideset produces a PDF that is too large (>35MB) and breaks Overleaf integration.
In these cases the PDF must be moved manually to the Google Drive SLDS folder (e.g. `Teaching/I2ML/slides_website` for I2ML and SL). Create a "view only" public share link to the course website where appropriate (see [here for I2ML and SL](https://github.com/slds-lmu/i2ml/blob/main/content/chapters/00_all/_index.md?plain=1))

Alternatively, to create 4:3 slides (without margin):

```sh
lecheck compile -l sl --preclean --pdf-copy

cd lecture_sl/slides/all
make slides-nomargin
```

Please note that this `all` slideset merely aggregates the existing PDFs, so if you want to change the margin setting you have to rerender *all* slides in the lecture (e.g. via `lecheck compile -l i2ml --preclean --no-margin` for all of I2ML)

## Finding Unused Files

See the [Slide Reproducibility and Unused Files](Slide-reproducibility-and-unused-files) wiki page for a comprehensive guide on identifying unused figures, unused scripts, and verifying script reproducibility using the `lese` audit tools.

<details>
<summary>Legacy approach (before `lese` audit tools)</summary>

If you replace graphics with new files with a different file name, or if you remove slides with graphics in them, then make sure that you remove unused files.
To check if there are unused files in a `figure/` or `figure_man/`-folder, do the following:

- Run `make slides` and then `make check-files-unsed`

- Manually:
  1. Make sure you are in the folder that contains the `.tex`-files.
  2. Run `make slides`, which re-compiles all `.pdf`-files while creating a log of what files were used.
  3. Run `../../scripts/check_files_used.sh figure unused slides-*.tex` to list all files in the `figure/`-folder that are unused.
  4. Do the same for the `figure_man/`-folder: `../../scripts/check_files_used.sh figure_man unused slides-*.tex`.
  5. Remove the unused files from git. The easiest way to do this is to use `git rm <file>`, but you can also delete the file first and then "add the deletion": `rm <file>` followed by `git add <the file that was deleted>`. You can then commit.
  6. If you find that you deleted a file that should not have been deleted, you can retrieve it from the git history: [through the command line](https://stackoverflow.com/questions/7203515/how-to-find-a-deleted-file-in-the-project-commit-history) or by browsing the GitHub git history.

</details>
  
## Comparison to `slides-pdf` files (WIP)

In rare circumstances it can be necessary to visually compare slides as they are currently compiled against the reference slides stored in `slides-pdf`.

## Literature List

`make literature` compiles a chapter-wise literature list `chapter-literature-<chapter>.pdf`.

- Bibliopgraphy source is the chapter-specific `references.bib`, where **all entries** will be included in the literature list
  - Annotations must be made with the `annotation` field. No other extra fields are printed.
  - The `.bib` file must be compatible with `biblatex`. Not `bibtex`.
  - See also [this section in Slides about citing things](https://github.com/slds-lmu/lecture_service/wiki/Slides#citations-sourceref-and-furtherreading).
- The `<chapter>` part of the filename is the chapter folder, e.g. `ml-basics` in I2ML.
- The LaTeX template for this lives in `style/chapter-literature.tex`, and is identical across all lectures.
- The compiled `.pdf` is git-ignored by default in `./slides/<chapter>/`

**Release** the compiled PDF by copying it to `./slides-pdf` with the other final PDFs.
