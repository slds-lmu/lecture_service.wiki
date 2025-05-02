
## Global Rules

- Slides are modular and should represent about 15-20 minutes of material and be moderately self-contained.
- Nearly all slides, if possible, should be "flat itemize" lists. 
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

Each slide starts with a preamble and a title slide, looking approximately like this:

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

- Obligatory: `\documentclass` and the `preamble.tex` included from the `style` folder.
- `latex-math` includes used **as needed**. Do not include more than required.
- A `\title{}` command with the global lecture title. We may be able to optimize this in the future, but currently it is necessary.
- _Then_ the obligatory `\begin{document}`
- The `\titlemeta` macro for the title slide inserts the title slide with 4 positional arguments:
    1.  The lecture chunk title, e.g. \"CART\"
    2.  The title for this slide deck
    3.  Left: A figure
    4.  Right: An itemized list of learning goals 
- Keep it compact and do not include documentation comments
- Commands such as `\institute`, `\author` or `\date` are superfluous and ignored, so they should be removed if present
- Previously used commands such as `\lecture` and `lecturechapter` should also be removed if present, as their function is fulfilled via `\titlemeta`

Probably the easiest workflow: Copy-paste this from a RECENT topic-chunk.

## Frames

- Use descriptive and concise titles
  - They don't need to be repeated in the first sentence
  - They should describe what happens on the slide
  - Don't always repeat the chunk name in slide titles
- Use the standard Beamer `frame` environment for frames. 
  - No additional options should be needed for most slides
  - `frame2` and `framei` are custom environments we created for common case, see documentation below
  - If you **have** to use `verbatim` content, use the beamer frame option `[fragile]` instead of the deprecated `[containsverbatim]`
  - Refer to the official [beamer documentation](https://www.beamer.plus/Creating-Frames.html) for the frame environment.
- The **deprecated** `vbframe` environment is equivalent to `\begin{frame}[containsverbatim,allowframebreaks]`
  - Allows use of `\begin{verbatim} ...` elements --> rare, try to avoid this (see rule above about not putting code on slides)
  - Allows breaking up the slide into multiple frames if needed automatically or using `\framebreak` -> we also want to avoid this!
- Prefer to create additional slides with new/meaningful titles rather than rely on framebreaks

### Text Formatting

- Use `itemize` as a default for a new slide in most cases
  - One sentence / thought per line (roughly)
  - Exceptions like theorem slides or "one large image" slides exist.
  - No "hanging" words
  - Manual linebreaks (`\\`) can aid breaking up thoughts appropriately and avoid hanging words
- Keep within a maximum line width of 120 characters. 121 might be acceptable, 200 is not
- Avoid font size changes unless really necessary.
  - If needed, use e.g. `{\small text here}` rather than `\small text here \normalsize`
- Quote text using backticks and apostrophes ``` ``text'' ``` syntax to produce "text", rather than `"text"`. Use of `\enquote{}` from `csquotes` is not required in an English locale.
- Do not end items in enumerate/itemize environments with commas or periods if you have short or half sentences in the enumeration. Use commas/periods if you REALLY need them e.g. when you have multiple sentences. A slide is NOT a paper.


### Spacing and Layout

- No overcomplicated whitespace control
- `\vfill` should be used for vertical spacing
- Sparingly use `\vspace{...}` **only if precise control is needed**, which is _rare_.
- **Deprecated** macros `\lz` and `\dlz` are defined as `\vspace{0.5cm}` and `\vspace{1cm}` respectively and should be removed in favor of `\vfill`
- Manual line breaks with `\\` can be useful, but avoid `\\[1pt]` or similar to create manual spacing (rather use `\vfill` etc.)

- Units for `\vspace` etc. should make sense, i.e.
  - `em` and `ex` depend on font size, while `1cm` does not 
  - `em` is used for horizontal units ("width of an `m`")
  - `ex` is used for vertical ones ("height of an `x`")

## Custom Macros for Layout, Images, Citations

As of early 2025, we introduced several LaTeX helper macros to aid with common layout requirements.
They can be previewed in

- the [Demo Lecture PDF](https://slds-lmu.github.io/lecture_debug/lecture_debug/slides/demo/slides-demo-summary.pdf) 
- with the [the accompanying source LaTeX](https://github.com/slds-lmu/lecture_debug/blob/main/slides/demo/slides-demo-summary.tex)

### `splitV` column layout helpers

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

Within these, `\vfill` or `\vspace{}` should be used if needed to create vertical alignment.

### Image helpers (`\image{L, R, C}`)

Image helpers wrap `\includegraphics` and use `\textwidth` as default width with scaling relative to that

- `\image{file.png}`: Full-width image --- does not do any positional alignment like centering for maximum flexibility & compatibility with other environments
- `\image[0.5]{file.png}`: Image is scaled to 50% of `\textwidth` 
- `\image[0.5][CITEKEY]{file.png}`: Same width and inserts `Source: \citelink{CITEKEY}` underneath (see `c\itelink` docs below)
  - If the citation is desired the first optional argument has to be provided, i.e. `\image[1][CITEKEY]{file.png}` to create a full-width image.
  - If `CITEKEY` is misspecified and not found in `references.bib` there likely will not be an informative error message!

Variants for horizontal alignment with L, C, R suffixes used analogously with the same options:

- `\imageC{file.png}` creates horizontally centered image, probably used most often
- `\imageL[.2]{file.png}` creates horizontally left-aligned image using 20% of the width
- `\imageR[.5][CITEKEY]{file.png}` creates horizontally right-aligned image, 50% width, with source `CITEKEY` passed to `\citelink`.


### `\itemize` helpers with spacing and font size control

A suite of helpers with control for font size and item separation.  
THey are grouped by item separation, with font size being an optional argument:

- `itemizeS` for smaller item separation (spacing)
- `itemizeM` identical spacing to default `itemize`, but adds the font size control
  - The original `itemize` environment is untouched and equivalent to `itemizeM[normalsize]`
- `itemizeL` for larger item seperation
- `itemizeF` (formerly `itemizefill`) automatically stretches across the availabel vertical width. Please note that there might be undesirable interactions with other environments, including but not limited to `\splitV` and derivatives.

- All of these support font size arguments, e.g. `\begin{itemizeL}[large]`
- Font sizes are standard LaTeX sizes like `small`, `footnotesize`, `large`, defaulting to `normalsize`
- Powered by internal `kitemize` with key-value interface 

### Custm `frame` environments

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

- `framei` environment wrapsthe custom itemize environments to allow frames consisting only of `itemize` with font size / spacing control:
  - `fs` controls font sizer
  - `sep` control separation

```latex
\begin{framei}[fs=small,sep=S]{framei Environment Example}
  \item foo
  \item bar
\end{framei}
```

### Citations (`\citelink`)

The new cite button (as of 2024-05) is called `\citelink` and supersedes the old `\citebutton` command.

- In `<slide-name>.tex` files, use `\citelink{BIBREF}`, where `BIRBEF` **must** be all-caps and a cite-key defined in an accompanying `slides/<topic>/references.bib`
- Each `lecture_XYZ/slides/<topic>` subfolder has it's own `references.bib`
- Note that `BIBREF` is not directly verified, so if you misspecify it you will get an uninformative error message!
- In `references.bib`, only add most relevant information
  - Do not add e.g. ` note = {Accessed: 2024-11-17}`

<details>
<summary>Technical note</summary>
The preamble is set up such that package `biblatex` is only loaded if a `references.bib` is detected to avoid spurious errors.   
Note that the `biber` command must be available in `$PATH` / by `latexmk` for this to work.  
This should be the case ofr a normal LaTeX installation, but debugging is hard.
</details>

## Figures

- Figures not produced by us are added to the `figure-man` folder of the respective chapter
- When you include a graphic generated from code, ensure that
    - you add a comment specifying which script creates it
    - the file name is ideally descriptive / standardized such that this comment is not necessary (preferred!, See code style guide)
- Graphics should be included using the aforementioned `\image` macros
- Figure paths **must** start *relative to the slide* to make sure they compile locally:
  - **DO**: `\image{figure_man/ridge-vs-sgd-path.png}`
  - **DO NOT**: `\image{slides/regularization/figure_man/ridge-vs-sgd-path.png}`

<details>
<summary>Technical explanation</summary>

Overleaf automatically tab-completes figure paths based on the project root, but when compiling locally, that does not work.

It is possible to fix these file paths locally from the repository root if one is ready to 
  - a) invoke GNU `sed` 
  - b) confirm in a `git diff` view that no damage was done

```sh
sed -i -E "s\slides/[0-9a-z-]+/figure\figure\g" $(find slides -iname "*.tex")
```

</details>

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
