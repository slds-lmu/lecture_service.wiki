This document aims to serve as a style guide and best-practice reference
for lecture slides following the I2ML archetype. Since there are
approximately seven trillion ways of doing approximately the same thing
in LaTeX, and most of them are either deprecated since 1999,
semantically questionable, typographically incorrect, or just kind of
annoying to type, we intend to provide a somewhat consistent set of
rules to follow to ensure slides remain somewhat maintainable.

## Global Rules

- Keep within a maximum line width of 120 characters. 121 might be acceptable, 200 is not.
- Avoid indendation in most cases.



## Preamble

Each slide starts with the following elements, in that order:

1.  `\documentclass[11pt,compress,t,notes=noshow, xcolor=table]{beamer}`

2.  Inclusion of the global preamble file in `style/preamble.tex`

3.  `latex-math` includes **as needed**. Do not include more than required.

4.  A `\title{}` command with the global lecture title. We may be able
    to optimize this in the future, but currently it is necessary.

5.  The obligatory `\begin{document}`

6.  The `\titlemeta` macro for the title slide.

Probably the easiest workflow: Copy-paste this from a RECENT topic-chunk.

## The Title Slide

The `\titlemeta` macro inserts the title slide with a standardized
layout using fixed components in 4 positional arguments:

1.  The lecture chunk title, e.g. \"CART\"

2.  The title for this slide deck

3.  Left: A figure

4.  Right: An itemized list of learning goals 


Other commands such as `\institute`, `\author` or `\date` are superfluous and ignored, so they should be removed if present.
Previously used commands such as `\lecture` and `lecturechapter` should also be removed if present, as their function is fulfilled via `\titlemeta`


### Example

Keep it compact and do not include documentation comments:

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
    \item Understand the basic idea of bagging
    \item ...
}

```

## Frames

The `\vbframe` environment exists as shorthand for
`\begin{frame}[containsverbatim,allowframebreaks]` and enables frames
that work correctly even when containing `\begin{verbatim} ...` elements
and allow breaking up the slide into multiple frames if
needed using `\framebreak`.

Framebreaks should be used sparingly where it makes sense to not just create additional slides with new/unique titles.

## Regular Text

1.  Quote text using backticks and apostrophes ``` ``text'' ``` syntax
    to produce "text", rather than `"text"`. Use of `\enquote{}` from
    `csquotes` is not required in an English locale.

2.  Do not end items in enumerate/itemize environments with commas or
    periods if you have short or half sentences in the enumeration. Use
    commas/periods if you REALLY need them e.g. when you have multiple
    sentences. A slide is NOT a paper.

3.  Write SHORT, PRECISE sentences. If the sentence if ROUGHLY
    grammatically correct, that's fine. A slide is NOT a paper.

4.  You can abbreviate words (mainly technical terms) if an intelligent
    person can guess the abbreviation.

## Spacing and Layout

1.  `\vfill` exists to automatically keep elements spaced out vertically
    without requiring explicit units and should be the preferred option
    for vertical spacing in most situations.

2.  Use `\vspace{...}` sparingly **only if precise control is needed**, which is _rare_.

3.  Macros `\lz` and `\dlz` are defined as `\vspace{0.5cm}` and
    `\vspace{1cm}` respectively. If needed at all, these macros should be used
    rather than `\vspace` commands, but in almost all cases `\vfill` should be the default option to insert vertical space.


(Link layout helper macros here)

## Graphics


-  When you include a graphic generated from code, ensure that

    1.  you add a comment specifying which script creates it,
        however...

    2.  the file name is ideally descriptive / standardized such that
        this comment is not necessary (preferred!)
    
    - Example: `bernoulli-loss.R` generates `bernoulli-loss.png`

- Graphics should be included using a full `figure` environment, not just an `includegraphics` command. The size should be controlled relative to the `\textwidth`:

    ```latex
        \begin{figure}
        \centering
            \includegraphics[width=0.5\textwidth]{figure/fig.png}
            \caption{A figure caption}
            \label{fig:good-figure-label}
        \end{figure}    
    ```

  (A small set of custom macros to help with this is under works)

- **Importantly**, to ensure slides can compile both on Overleaf and locally, figure paths **must** start *relative to the
slide*:

  - **Good**: `\includegraphics{figure_man/ridge-vs-sgd-path.png}`

  - **Bad**:
    `\includegraphics{slides/regularization/figure_man/ridge-vs-sgd-path.png}`

  - Overleaf automatically tab-completes figure paths based on the project root, but when compiling locally, that option does not work (out of the box).
  -It is possible to fix these file paths locally from the repository root if one is ready to 
    - a) invoke GNU `sed` 
    - b) confirm in a `diff` view that no damages was done

    ```sh
    sed -i -E "s\slides/[0-9a-z-]+/figure\figure\g" $(find slides -iname "*.tex")
    ```

## Math

Math typesetting is aided by
[`latex-math`](https://github.com/slds-lmu/latex-math), a modular
collection of commonly used macros to make commonly used notation easy
to type and consistent.

In this wiki, [latex-math](latex-math.md) provides more technical information.


### latex-math

Use `latex-math`. Familiarize yourself with its contents. Are you
tempted to type `\sum\limits_{j=1}^p` to get $\sum\limits_{j=1}^p$? Use
`\sumjp` from `basic-math.tex` instead.


### Miscellany

1.  Do not use `{ }` around single-character elements unless required:\
    To display $e^x$, use `e^x` rather than `e^{x}`

2.  Use `\[ ... \]` to denote display math rather than `$$ ... $$` (See
    [here for an
    explanation](https://tex.stackexchange.com/questions/503/why-is-preferable-to)), or use `\begin{equation*}` directly (which is equivalent in our case where we use `amsmath`)

3.  Do not mix English orthography and math formulas. An equation in
    display math should not be ended with a `.` or other
    punctuation --- place these outside the math environment, if
    required at all.

4.  Matrix transposition is denoted using `^\top`, not `^T`:
    $\left(\mathbf{X}^\top \mathbf{X}\right)^{-1}$ rather than
    $\left(\mathbf{X}^T \mathbf{X}\right)^{-1}$

5.  For delimiters such as parentheses and vertical bars, the
    paired delimiters are discouraged and should only be used when absolutely necessary:

    -  `\left(  \right)` $$\left(\sum_{i=1}^n x_i^2 + y_i^2 \right)$$

    -  `\lvert  \rvert` $$\lvert \sum_{i=1}^n x_i^2 + y_i^2 \rvert$$

    -  `\lVert  \rVert` $$\lVert \sum_{i=1}^n x_i^2 + y_i^2 \rVert$$

    whereas the simpler versions are preferred for readibility:

    -  `(  )` $$( \sum_{i=1}^n x_i^2 + y_i^2 )$$

    - `|  |` $$| \sum_{i=1}^n x_i^2 + y_i^2 |$$

    -.  `||  ||` $$|| \sum_{i=1}^n x_i^2 + y_i^2 ||$$
