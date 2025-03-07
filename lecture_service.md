The service repo where you probably found this wiki.

To set it up, start by cloning it locally:

```sh
git clone --single-branch https://github.com/slds-lmu/lecture_service.git
cd lecture_service
```

## Prerequisites

The repo contains a `Makefile` for important functionality. 
Run `make help` to see a list of options.

Scripts to install R, LaTeX, and system dependencies are located in `scripts/`.
This should work reproducibly on recent Ubuntu versions as it does on GitHub actions, but some system tools will need special handling on other OSes.
It also works on macOS, but for Windows specifically it is most likely only possible to work with this setup using [WSL](https://learn.microsoft.com/en-us/windows/wsl/install).

```sh
# Install everything below
make install

# Install R packages
make install-r

# Install LaTeX packages via TinyTeX
make install-tex

# Optional: Attempt to install diff-pdf (from source) and diff-pdf-visually (via pip)
make install-tools-ubuntu

# Since this is also an R package, install it with e.g.
make install-service
```

## Additional Functionality 

The service repo has grown additional functionality apart from slide-related things.

### Counting Files

A separate quarto file can be rendered to count all files per directories in lecture folders.
If you have not set up this repository already, run:

```sh
git clone --single-branch https://github.com/slds-lmu/lecture_service.git
cd lecture_service
make download
make install-service
```

And then render the report:

```
quarto render file_counts.qmd
```

## Dependencies

These dependencies are installed via the `Makefile` as described above

### LaTeX Dependencies (Required)

```{=html}
> [!CAUTION]  
> The LaTeX version expected by out setup is currently **TeX Live 2024** for slides to compile correctly, and to avoid painful updating issues in the long run we will try to continuously maintain compatibility with the latest TeX Live version.
> You can check this in the terminal of Linux/macOS/WSL with `tlmgr --version`, which should show e.g.
```

```
tlmgr revision 71331 (2024-05-24 09:30:36 +0200)
tlmgr using installation: <some path>/TinyTeX
TeX Live (https://tug.org/texlive) version 2024
```

LaTeX dependencies are installed via `scripts/install_tex_deps.R` or `make install-tex` via TinyTeX (recommended) or system `tlmgr`.

I recommend installing [TinyTeX](https://yihui.org/tinytex/) to manage TeX Live, as I found it to be easy and reliable, and you are independent from whatever your OS package manager offers.

Install it in R:

```r
install.packages("tinytex")
tinytex::install_tinytex()
```

To make sure you can compile slides locally:

```r
# tinytex emulates latexmk and installs missing latex packages automatically.
# Wrapper fun in service repo just sets working directories automatically
lese::compile_slide_tinytex("lecture_i2ml/slides/cart/slides-cart-splitcriteria-classification.tex")
```

Or using `latexmk` internally instead of TinyTeX:

```r
lese::compile_slide("lecture_i2ml/slides/cart/slides-cart-splitcriteria-classification.tex")
```

### Tools for Slide-Checking (Optional)

These are installed via `scripts/install_tools_ubuntu.sh` or `make install-tools-ubuntu`.

- [`diff-pdf-visually`](https://pypi.org/project/diff-pdf-visually/): For a simple parseable check, e.g.

```sh
❯ diff-pdf-visually slides-forests-proximities.pdf ../../slides-pdf/slides-forests-proximities.pdf
  Temporary directory: /var/folders/n1/p1hxy7856nndrd0njv0lxzgw0000gn/T/diffpdfdy0681qc
  Converting each page of the PDFs to an image...
  PDFs have same number of pages. Checking each pair of converted images...
Min sig = 14.1795, significant?=True. The PDFs are different. The most different pages are: page 5 (sgf. 14.1795), page 2 (sgf. 14.6277), page 4 (sgf. 15.1376), page 7 (sgf. 16.1474), page 3 (sgf. 16.6224).
```

This needs to be installed and in your `$PATH`, such that `processx::process()` can run it.
The output is used to automatically check if it is necessary to run `diff-pdf`.


- [`diff-pdf`](https://vslavik.github.io/diff-pdf/), for an actual visual comparison for your eyeballs:

```sh
diff-pdf --view slides-forests-proximities.pdf ../../slides-pdf/slides-forests-proximities.pdf
```

This is used to produce PDFs of only the differences at `comparison` and for the HTML table.
