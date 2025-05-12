The service repo where you probably found this wiki.

To set it up, start by cloning it locally:

```sh
git clone https://github.com/slds-lmu/lecture_service.git
cd lecture_service
```

## Setup

The repo contains a `Makefile` for important functionality. 
Run `make help` to see a list of options.

Scripts to install R, LaTeX, and system dependencies are located in `scripts/`.
This should work reproducibly on recent Ubuntu versions as it does on GitHub actions, but some system tools will need special handling on other OSes.
It also works on macOS, but for Windows specifically it is most likely only possible to work with this setup using [WSL](https://learn.microsoft.com/en-us/windows/wsl/install).

```sh
# Install everything below
make install

# Or alternative, step by step
# Install R packages for t
make install-r

# Install LaTeX packages via TinyTeX
make install-tex

# Optional: Attempt to install diff-pdf (from source) and diff-pdf-visually (via pip)
make install-tools-ubuntu

# Since this is also an R package, install it with e.g.
make install-service
```

## Latex Service / Macro / Style files

The repo contains a bunch a bunch of service files, to set up the slides and enable some macros documented here in the wiki.
You likely don't need to bother with this at at all, but this docs at least the file layout and their respective purposes.
All of these files are in subfolder "style" and will be copied over into the child lecture repo, when a service PR is generated. 
So don't change them locally.

* preamble_slides.tex, preamble_exercises.tex, preamble_cheatsheets.tex: Latex preamble files, included in the respective 3 latex file groups, setting up latex packages, etc.

* frame2.sty, framei.sty, image.sty, splitV.sty, customitemize.sty: These are all files defining the latex helper macros.

* beamerposter.sty: WTF is that

* beamerthememlr.sty: WTF is that

* lmu-lecture.sty: WTF is that

## Additional Functionality 

The service repo has grown additional functionality apart from slide-related things.

### Counting Files

A separate quarto file can be rendered to count all files per directories in lecture folders.
If you have not set up this repository already, run:

```sh
make install-service
```

And then render the report:

```
quarto render file_counts.qmd
```


### Optional Tools for Slide Comparison 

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

This is used to produce PDFs of only the differences at `./comparison` and for the HTML table.
