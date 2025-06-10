
## Global Rules

- Slides are modular and should represent about 15-20 minutes of material and be moderately self-contained.
- Write SHORT, PRECISE sentences. If the sentence if ROUGHLY grammatically correct, that's fine. A slide is NOT a paper.
- You can abbreviate words (mainly technical terms) if an intelligent person can guess the abbreviation.
- Don't put code on the slides: 
  - The theory is orthogonal to issues of implementation (in theory)
  - Code is left strictly for exercises/ practice sessions.
- Outdated content which is commented out and _clearly, obviously_ no longer relevant should be removed (when in doubt, ask).
- Avoid indendation in most cases
- When working on slides on Overleaf, adhere to rules described in [Overleaf-and-GitHub-Integration](https://github.com/slds-lmu/lecture_service/wiki/Overleaf-and-GitHub-Integration)

## File Structure

**Slides** are located at

```
lecture_XYZ/slides/<topic>/<slide-name>.tex
```

where `<slide-name>` starts with `slide-` or `slide01-` and is also often referred to as a "chunk".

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

## Preamble & Title Slide

Each slideset starts with a preamble and a title slide, looking approximately like this:

```tex
\documentclass[11pt,compress,t,notes=noshow, xcolor=table]{beamer}

\input{../../style/preamble}
\input{../../latex-math/basic-math.tex}
\input{../../latex-math/basic-ml.tex}

\title{Introduction to Machine Learning}

\begin{document}

\titlemeta{Random Forest}{Bagging Ensembles}{
    figure_man/rf_majvot_averaging.png
}{
    \item The basic idea of bagging
    \item The second learning goals
}
```

- `latex-math` includes used **as needed**. Do not include more than required.
- The `\titlemeta` macro for the title slide inserts the title slide with 4 positional arguments:
    1.  The lecture chunk title, e.g. \"CART\"
    2.  The title for this slide deck
    3.  Left: A figure
    4.  Right: An itemized list of learning goals 

## Frames

- Use descriptive and concise titles, the title is part of the content, don't repeat if not really necessary,
  don't mindlessly copy-paste titles
- Nearly all slides, if possible, should be "flat itemize" lists. 
- Nearly all slides should use `framei`, maybe if needed `frame2`, those are custom environments, see docs below
- For verbatim slides we unfortunately still need `\begin{frame}[fragile]`
- Dont use framebreak, create new frames

### Text Formatting

- One sentence / thought per line (roughly)
- No "hanging" words
- Manual linebreaks (`\\`) can aid breaking up thoughts appropriately and avoid hanging words
- Avoid font size changes unless really necessary.
- Quote text using backticks and apostrophes ``` ``text'' ``` syntax to produce "text", rather than `"text"`. Use of `\enquote{}` from `csquotes` is not required in an English locale.
- Use special markup or special latex cmds VERY VERY rarely. Normal text, formulas, maybe SOMETIMES textbf for VERY important stuff

### Spacing and Layout

- No overcomplicated whitespace control
- `\vfill` and `\spacer` should be used for vertical spacing, the former more often

## Custom Macros for Layout, Images, Citations


Below are some macros for easier creation of column layouts and images. Always use them. 
They make the tex code way shorter, more readable and maintainable. 
A usual slide is "framei", with some flat items, maybe a pic, maybe the pic is displayed in a separate column. 
These are precisely the cases the macros cover. 

Demo files to see the macros in action:
- the [Demo Lecture PDF](https://slds-lmu.github.io/lecture_debug/lecture_debug/slides/demo/slides-demo-summary.pdf) 
- with the [the accompanying source LaTeX](https://github.com/slds-lmu/lecture_debug/blob/main/slides/demo/slides-demo-summary.tex)


### `splitV` column layout helpers

- The `\splitV` helpers should be used to replace any `\begin{columns}` and `\begin{minipage}` environment for splitting slide content into aligned columns, see [their definition here](https://github.com/slds-lmu/lecture_service/blob/main/service/style/splitV.sty) and a short description below.
- Create two columns that are either **B**ottom, **C**entered, or **T**op aligned
- The main variants for `{B, C, T}` exist:
  - `\splitVTT`: Both columns top-aligned
  - `\splitVCC`: Centered columns
  - `\splitVBB`: Bottom-aligned columns
- Further permutations may be added in the future if frequently needed
- `\splitVCC[0.3]{left}{right}` Makes left column take up 30%, right column 70% of the width.
- `\splitV{left content}{right content}`: Alias for `\splitVCC`

### Special cases for column layouts

- `\splitVCompact`: Like `\splitVTT`, but allows the specification of both column widths to add up to less than 100% of the available width, in which case only the requested space will be used. `\splitVTT` however will always use the full available width.
- `\twobytwo{A}{B}{C}{D}`: Creates a quadrant layout with equally-sized quadrants and vertical centering of content
- `\gridLayout[0.3]{A}{B}{C}{D}` like `\twobytwo` but the optional argument specifies the left column width

- `\splitVThree{A}{B}{C}` is like `\splitVCC` top-aligned but with 3 columns of equal width
- `\splitVThreeCustom[0.2]{0.3}{0.4}{A}{B}{C}` is like `\splitVThree` but all column widths are specified explicitly.

Within these, `\vfill` or `\spacer` should be used if needed to create vertical alignment.

### Image helpers (`\image{L, R, C}`)

Image helpers wrap `\includegraphics` and use `\textwidth` as default width with scaling relative to that

- `\image{file.png}`: Full-width image --- does not do any positional alignment like centering for maximum flexibility & compatibility with other environments
- `\image[0.5]{file.png}`: Image is scaled to 50% of `\textwidth` 
<<<<<<< Updated upstream
- `\image[0.5][CITEKEY / URL]{file.png}`: Inserts a `Source: \sourceref{CITEKEY / URL}` underneath (see `\sourceref` docs below) 
  - What is used is autodetected ("http://" part from the URL)
  - Note that using a URL is more "natural" and also convenient. 
  - A `CITEKEY` should be used for "this is useful extra material to study" not "I took this image from this random webpage". 
- If the src is provided, you need to set the scale arg as well, e.g., `\image[1][CITEKEY]{file.png}`. 
- If `CITEKEY` is misspecified and not found in `references.bib`, there likely will not be an informative error message!
||||||| Stash base
- `\image[0.5][CITEKEY]{file.png}`: Same width and inserts `Source: \citelink{CITEKEY}` underneath (see `c\itelink` docs below)
  - If the citation is desired the first optional argument has to be provided, i.e. `\image[1][CITEKEY]{file.png}` to create a full-width image.
  - If `CITEKEY` is misspecified and not found in `references.bib` there likely will not be an informative error message!

Variants for horizontal alignment with L, C, R suffixes used analogously with the same options:

- `\imageC{file.png}` creates horizontally centered image, probably used most often
- `\imageL[.2]{file.png}` creates horizontally left-aligned image using 20% of the width
- `\imageR[.5][CITEKEY]{file.png}` creates horizontally right-aligned image, 50% width, with source `CITEKEY` passed to `\citelink`.
=======
- `\image[0.5][CITEKEY]{file.png}`: Same width and inserts `Source: <link>` underneath (uses `\sourceref`, see docs below)
  - If the citation is desired the first optional argument has to be provided, i.e. `\image[1][CITEKEY]{file.png}` to create a full-width image.
  - If `CITEKEY` is misspecified and not found in `references.bib` there likely will not be an informative error message!

Variants for horizontal alignment with L, C, R suffixes used analogously with the same options:

- `\imageC{file.png}` creates horizontally centered image, probably used most often
- `\imageL[.2]{file.png}` creates horizontally left-aligned image using 20% of the width
- `\imageR[.5][CITEKEY]{file.png}` creates horizontally right-aligned image, 50% width, with source `CITEKEY` passed to `\citelink`.
>>>>>>> Stashed changes

Variants for other horizontal alignments are: \imageL and \imageR, with the same args for left and right.

### `\itemize` helpers with spacing and font size control

A suite of helpers with control for font size and item separation.  
They are grouped by item separation, with font size being an optional argument:

- `itemizeS` for smaller item separation (spacing)
- `itemizeM` identical spacing to default `itemize`, but adds the font size control
  - The original `itemize` environment is untouched and equivalent to `itemizeM[normalsize]`
- `itemizeL` for larger item separation
- `itemizeF` automatically stretches across the available vertical width. Please note that there might be undesirable interactions with other environments, including but not limited to `\splitV` and derivatives.

- All of these support font size arguments, e.g. `\begin{itemizeL}[large]`
- Font sizes are standard LaTeX sizes like `small`, `footnotesize`, `large`, defaulting to `normalsize`


### Custom `frame` environments

- `frame2` is like `frame` but has an argument for font size on this frame only
- This also affects nested environments (`itemize`, `splitV`)


```tex
\begin{frame2}[small]{Example with Small Font Size}
  This entire frame uses the small font size.
  
  \begin{itemize}
    \item All items in this list will also use the small font size
  \end{itemize}
\end{frame2}
```

- `framei` environment wraps the custom itemize environments to allow frames consisting only of `itemize` with font size / spacing control:
  - `fs` controls font sizer
  - `sep` control separation

```latex
\begin{framei}[fs=small,sep=S]{framei Environment Example}
  \item foo
  \item bar
\end{framei}
```

### Citations (`\sourceref` and `\furtherreading`)

There are twop macros for different contexts, both create differrent-looking clickable beamer-buttons:

- `\furtherreading{CITEKEY}`: Declare "this is a useful reference, look at it"
  - `CITEKEY` must be in `references.bib` and must have a `url` field for the button to link to
  - Use this for things that should go in the chapter-wise literature list (so no Wikipedia articles etc.)
- `\sourceref{CITEKEY}` and `\sourceref{<some url>}`: Declare "this is where we got the image / table / whatever from"
  - Use a `CITEKEY` if the source is in references.bib anyway (like an important book or paper)
  - Use a URL if the source is e.g. a Wikipedia page, some blog, something that should not go on the chapter-wise literature list

Keep in mind that:

- `CITEKEY` **must** be all-caps and a cite-key defined in an accompanying `slides/<topic>/references.bib`
- Each `lecture_XYZ/slides/<topic>` subfolder has it's own `references.bib`
- Note that `CITEKEY` is not directly verified, so if you misspecify it you will get an uninformative error message!
- In `references.bib`, only add most relevant information
  - Do not add e.g. ` note = {Accessed: 2024-11-17}`

<details>
<summary>Technical note</summary>
The preamble is set up such that package `biblatex` is only loaded if a `references.bib` is detected to avoid spurious errors.   
Note that the `biber` command must be available in `$PATH` / by `latexmk` for this to work.  
This should be the case ofr a normal LaTeX installation, but debugging is hard.
</details>

## Figures

- When you include a graphic generated from code, ensure that
    - you add a comment specifying which script creates it
    - the file name is ideally descriptive / standardized such that this comment is not necessary (preferred!, See code style guide)
- Include them with the `\image` macros
- Figure paths **must** start *relative to the slide* to make sure they compile locally:
  - **DO**: `\image{figure_man/ridge-vs-sgd-path.png}`
  - **DO NOT**: `\image{slides/regularization/figure_man/ridge-vs-sgd-path.png}`
  - Watch out: Overleaf automatically tab-completes figure paths based on the project root :(

### Google Figures

Google Figures are stored in the [G-Drive](https://drive.google.com/drive/folders/1JVlK94X7-h1DNaUo-gxOvIyVZph42iHj)

## Math

- Use [latex-math](https://github.com/slds-lmu/lecture_service/wiki/latex-math) for common symbols
- Extend latex-math where necessary
-  Do not use `{ }` around single-character elements unless required:
   -  To display $e^x$, use `e^x` rather than `e^{x}`
-  Use `$$ ... $$` to denote display math [others disagree, but we accept that](https://tex.stackexchange.com/questions/503/why-is-preferable-to)
-  The `equation` environment is equivalent to `\[ ... \]`, which we do not use in favor of the simple `$$ ... $$`.
-  Do not use `eqnarray` and remove it where you see it. It has been deprecated for years and `align` or `$$ ... $$` is usually preferred.
-  Only use `align` environments if you truly need alignment, use `$$ ... $$` instead
-  Do not use English orthography (`.`, `,`) in math formulas
-  Matrix transposition is denoted using `^T`
    $(\mathbf{X}^T \mathbf{X})^{-1}$ rather than
    $(\mathbf{X}^\top \mathbf{X})^{-1}$
-  For delimiters such as parentheses and vertical bars, the "simple" versions are preferred:
   -  `(  )` $$( \sum_{i=1}^n x_i^2 + y_i^2 )$$  
   - `|  |` $$| \sum_{i=1}^n x_i^2 + y_i^2 |$$  
   - `||  ||` $$|| \sum_{i=1}^n x_i^2 + y_i^2 ||$$  
- If absolutely necessary, paired delimiters can be used:
  -  `\left(  \right)` $$\left(\sum_{i=1}^n x_i^2 + y_i^2 \right)$$
  -  `\lvert  \rvert` $$\lvert \sum_{i=1}^n x_i^2 + y_i^2 \rvert$$
  -  `\lVert  \rVert` $$\lVert \sum_{i=1}^n x_i^2 + y_i^2 \rVert$$
