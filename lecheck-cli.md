The [lecture_service](https://github.com/slds-lmu/lecture_service/wiki/lecture_service) repo contains an R package and a companion command line tool `lecheck`, initially developed to check if slides are compiling correctly across all lectures.  
It is quite generic and accidentally also included most functionality provided by the `Makefile` for slides.

- To use it, symlink `./inst/lecheck` into your `$PATH` either manually or [using the bundled R package `lese::install_lecheck()`](https://slds-lmu.github.io/lecture_service/reference/install_lecheck.html)
- Note that it must be run from the root of `lecture_service` and assumes lecture repos are located there as well.
- It is still experimental and features can and will change.


```sh
$ lecheck --help
SLDS Lecture Checker.

Usage:
  lecheck [compile] [compare] [clean] [--lecture=<lc>] [--chapter=<tc>] [--slide=<sn>] [--preclean] [--postclean] [--no-margin] [--background] [--pdf-copy] [--verbose] [--tinytex | --docker]
  lecheck compile [--pdf-copy] [--tinytex | --docker] [--background]
  lecheck compare [--no-comparison-pdf] [--background]
  lecheck clean [--background]
  lecheck everything [--no-comparison-pdf] [--background]
  lecheck list [--lecture=<lc>] [--chapter=<tc>]
  lecheck (-h | --help)
  lecheck --version

Example:
  lecheck compile -l i2ml
  lecheck compile -t cart
  lecheck compare -s slides-basics-riskminimization
  lecheck clean -l i2ml
  lecheck list

  # ...
```

- Abbreviations can be used, i.e. `i2ml` rather than `lecture_i2ml`
- The tool automatically identifies the correct chapter assuming both chapter and `.tex` file names are unique across all lectures.

### Examples

- Compile the `regularization` chapter in SL

```sh
lecheck compile -t regularization
```

- Remove all LaTeX detritus and output PDF from all slides in the lecture.

```sh
lecheck clean -l lecture_sl
```

- Compile only a single slide chunk

```sh
lecheck compile -s slides-regu-early-stopping
```

- Compile all of I2ML from scratchL

```sh
lecheck compile -l i2ml --preclean
```

- Use TinyTeX's `latexmk` emulation that automatically installs missing LaTeX packages:

```sh
lecheck compile -s slides-regu-early-stopping --tinytex
```

- Using `docker` to use an encapsulated version of `latexmk` from a fixed environment:

```sh
lecheck compile -s slides-regu-early-stopping --docker
```

Or for an entire chapter, including the copy of PDFs to `slides-pdf` and a cleanup of intermediate files beforehand:

```sh
lecheck compile -t cart --docker --pdf-copy --preclean
```


- Compile a a file without the speaker margin

```sh
lecheck compile -s slides-regu-early-stopping --no-margin
```
