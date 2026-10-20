## Structure

- Exercises are organized chapter-wise. Each folder will contain
  - a subdirectory `figure` for plots,
  - a subdirectory `ex_rnw` that contains .Rnw files with single exercises (prefixed with `ex_`) and associated solutions (prefixed with sol `sol_`),
  - one or multiple exercise sheets (prefixed with `ex_`) and associated solutions (prefixed with `sol_`), sourcing the single snippets from `ex_rnw`,
  - a collection file (prefixed with `collection_`) that assembles all exercises for the given topic (those currently used in the exercise sheets, further existing material, ideas, URLs, ...)

## Compilation

Compiling the slides should be done via the Makefile: Type `make all` and it will render all exercises, solutions and collection files, or `make <FILE>.pdf` to render a specific file `<FILE>.Rnw`.

`make` will automatically move a copy of the compiled `ex_` and `sol_` PDFs (i.e., those that will appear on the website) to the `exercises-pdf` directory. From there, files can be copied into the respective course website repository in case of a new release.

When creating new exercise sheets or collection files, please use the setup provided in `style/preamble_ueb.Rnw` and `style/preamble_ueb_coll.Rnw`. 
These files should be centrally collected in [lecture_service/service/style](https://github.com/slds-lmu/lecture_service).


## Specifics for I2ML

As of early 2025, I2ML is the only lecture that a) needs to accomodate the KI-Campus and b) has switched to [quarto](https://quarto.org/) for exercises to more easily incporporate R and Python examples simultaneously.

The following documentations currently only relevant for I2ML, but in the future we plan to move more lectures to quarto. Note that the I2ML setup is more complex then technically required due to the additional need for Jupyter notebooks for the KI-Campus.

### Structure

Exercises are organized chapter-wise and implemented in quarto (which you need to install on your local machine). Folders typically contain
  - a subdirectory `figure` for plots,
  - `exercise.qmd`, the location of the entire exercise including solutions (we don't want exercises sourced from subfiles anymore).
  - `exercise.html`, the main HTML file used in the exercise session. Compiled from `exercise.qmd`
  - `ex_exercise_py.ipynb` / `ex_exercise_R.ipynb`, notebooks with empty code cells. Mainly for KI campus.
  - `sol_exercise_py.ipynb` / `sol_exercise_R.ipynb`, end-to-end executable notebooks. `exercise.qmd` sources notebook cells.
  
### Editing

#### Global

- `exercises/_quarto/i2ml_theme.scss`: theme file, edit for global settings like colors.
- `exercises/_quarto/latex-math.qmd`: copy of `latex-math` commands wrapping macros in dollar signs so file can be sourced by `exercise.qmd`. Feel free to come up with better option and/or automatic update rule for `latex-math` updates. (N.B.: There is ongoing work to prepare this in the latex-math repo)
- `exercises/_quarto.yml`: theme file, edit for global header options.

#### Chapter-specific

- `exercises/chapter/exercise.qmd`: edit in text editor or RStudio. Key block types: code chunks, callouts, conditional blocks (controlled by options added to `quarto render`, see below).
- `exercises/chapter/sol_exercise_py.ipynb`: edit and run on Jupyter server via `jupyter notebook sol_exercise_py.ipynb`. :warning: Make sure to operate from within virtual environment (use/update `exercises/python-i2ml.yml` / `exercises/python-i2ml-requirements.txt`); better solution with, e.g., `poetry` might be worth considering). NB: `exercises/chapter/exercise.qmd` sources cell output w/o executing the notebook again, so you need to run corresponding cells in Jupyter for them to appear correctly.
- `exercises/chapter/sol_exercise_R.ipynb`: same as Python notebook but with specific kernel. From within virtual environment, run `R -e "install.packages('IRkernel')"`, then `R -e "IRkernel::installspec()"`, then `jupyter notebook sol_exercise_py.ipynb --kernel=ir`. :construction: You might need to install additional packages via `R -e "install.packages('package')"`; ideally, the kernel should be created using `exercises/R-i2ml.yml`--making this work (and updating the requirements) is an open issue.
- Remember to update `exercises/chapter/ex_exercise_py.ipynb` after editing `exercises/chapter/sol_exercise_py.ipynb` (KI campus demands these empty exercise notebooks; feel free to come up with an automated process to create them from the full ones).
  
#### Compilation

Compiling the exercises should be done via the **Makefile**.
  - Remove auxiliary files by running `make clean` from within the corresponding folder.
  - Use case 1: you want to **compile a single** exercise. Run `quarto render exercise.qmd --to html` (HTML) or `quarto render exercise.qmd --to pdf` (PDF), possibly adding `--profile=solution` if you want solutions to be included. :warning: Always pass `--to` explicitly. Which format you get without it depends on how your Quarto version merges the document metadata (which declares `format: pdf` for the PDF preamble) with `_quarto.yml` -- without `--to html` you may end up with a PDF.
    - 1a: the above command renders to **HTML**.
    - 1b: adding `--to=pdf` renders to **PDF**.
  - Use case 2: you want to **compile all** exercises in a folder.
    - 2a: use `make exhtml` (w/o solutions, rendered to `exercise_ex.html`) or `make solhtml` (incl. solutions, rendered to `exercise.html`). :warning: The solution HTML keeps the plain file name because the course website links to it.
    - 2b: use `make expdf` (w/o solutions) or `make solpdf` (incl. solutions). The resulting PDFs will be suffixed with `_ex.pdf` or `_all.pdf`.
  - Use case 3: you want to **copy all** PDFs in a folder to update the corresponding files in `exercises-pdf`. Use `make copy-all`. :warning: The [course website](https://slds-lmu.github.io/i2ml/) links to `exercises-pdf`, so make sure you only update the files in there if you want to release them on the website.
  - Use case 4: you want to **compile and copy all** exercises in a folder to update the corresponding files in `exercises-pdf`. Use `make all`. :warning: The [course website](https://slds-lmu.github.io/i2ml/) links to `exercises-pdf`, so make sure you only update the files in there if you want to release them on the website.

### Known Issues :bug:

- Compiling exercises w/o solution (single or all) might fail: solution notebooks are included in the YAML header but won't be used in conditional compilation, causing an error :arrow_right: wait for quarto option to handle conditionals in header / manually remove notebook from header before compilation
- Sourcing two notebook cells in direct succession doesn't work :arrow_right: place some text in between
- Some comments in `latex-math` files contain explanations like "theta^[t]" which quarto interprets as footnote :arrow_right: remove those in `exercises/_quarto/latex-math.qmd`
