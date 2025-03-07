
The [lecture_service]() repo contains an R package and a companion command line tool `lecheck`, initially developed to check if slides are compiling correctly across all lectures.  
It is quite generic and accodentally also included most functionality provided by the `Makefile` for slides.

To use it, symlink `./inst/lecheck` into your `$PATH` either manually or [using the bundled R package `lese::install_lecheck()`](https://slds-lmu.github.io/lecture_service/reference/install_lecheck.html)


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

#### Compile `all` slides

See [Teaching DevOps Wiki](https://github.com/slds-lmu/lecture_service/wiki).


## Slide Compilation & Checking

If all required software is installed (see next section), you can run

```sh
make site
```

which produces a site at `_site/index.html`.

`_site/` also contains `lecture_*` folders which *do not* contain the entire lecture repositories, but only the rendered slide PDF files.
These are used for visual comparison of PDFs produced from `<slide>.tex` files and the "known good" `slide-pdf/<slide>.pdf` file.
It also contains a `comparison` folder, which contains PDF diffs produced by [`diff-pdf`](https://github.com/vslavik/diff-pdf).
These notably only contain the pages that actually contain some (possibly very minor) differences.

For manual use in R you can also use the helper functions in `R/` directly.

Or, if you prefer to work from the terminal, I experimentally wrapped most functionality in a command-line tool, see `./inst/lecheck --help`.  
The following examples assume that you have added or symlinked `lecheck` into your `$PATH`:

```sh
# List topics in given lecture
lecheck -l lecture_i2ml

# Compile and then compare all slides in i2ml, using lazy shorthand for i2ml
lecheck compile -l i2ml
lecheck compare -l i2ml

# Only the forests topic (auto-detects that this is in i2ml as slide names and topics are assumed to be unique)
lecheck compile -t forests
```
