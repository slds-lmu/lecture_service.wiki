The [lecture_service](https://github.com/slds-lmu/lecture_service/wiki/lecture_service) repo contains an R package and a companion command line tool `lecheck`, initially developed to check if slides are compiling correctly across all lectures.  
It is quite generic and accidentally also included most functionality provided by the `Makefile` for slides.

- To use it, symlink `./inst/lecheck` into your `$PATH` either manually or [using the bundled R package `lese::install_lecheck()`](https://slds-lmu.github.io/lecture_service/reference/install_lecheck.html)
- Note that it must be run from the root of `lecture_service` and assumes lecture repos are located there as well.
- It is still experimental and features can and will change.


```{sh}
$ lecheck --help

SLDS Lecture Checker.

Usage:
  lecheck [compile] [compare] [clean] [--lecture=<lc>] [--topic=<tc>] [--slide=<sn>] [--preclean] [--postclean] [--no-margin] [--background] [--pdf-copy] [--verbose] [--tinytex | --docker]
  lecheck compile [--pdf-copy] [--tinytex | --docker] [--background]
  lecheck compare [--no-comparison-pdf] [--background]
  lecheck clean [--background]
  lecheck everything [--no-comparison-pdf] [--background]
  lecheck list [--lecture=<lc>] [--topic=<tc>]
  lecheck (-h | --help)
  lecheck --version

Example:
  lecheck compile -l i2ml
  lecheck compile -t cart
  lecheck compare -s slides-basics-riskminimization
  lecheck clean -l i2ml
  lecheck list

Options:
  -h --help             Show this screen.
  --version             Show version.
  everything            Runs check_slides_many(), which saves results to a file rather than displaying them.
  list                  List all lectures and topics found in this directory.
  -l --lecture=<lc>     Lecture repository, e.g. "lecture_i2ml".
                        Can be abbreviated (dropping "lecture_" prefix) [default: NULL].
  -t --topic=<tc>       Lecture topic, e.g. "cart".
                        Assumed to be unique across lectures.
                        Takes precedence over --lecture [default: NULL].
  -s --slide=<sn>       Slide name, e.g. slides-boosting-cwb-basics.
                        No need for file extension etc. [default: NULL].
                        Takes precedence over --lecture and --topic.
  --no-margin           If set, compiles slides without speaker margin, i.e. 4:3 layout.
  --pdf-copy            Copy rendered slides to slides-pdf/<slide-name>.tex.
  --no-comparison-pdf   Do not render comparison PDFs to comparison/.
  --preclean            Cleans up using `latexmk -C` before compilation.
  --postclean           Cleans up using `latexmk -c` after compilation.
  --tinytex             Use TinyTex latexmk emulation to auto-install missing packages.
                        Mutually exclusive with `--docker`.
  --docker              Use dockerized latexmk for compilation. See ?latexmk_docker().
  --background          Do not wait for compilation for status checks. Not applicable if --tinytex is used.
                        Note that this still enumerates lectures and topics but omits status reports. 
```

- Abbreviations can be used, i.e. `i2ml` rather than `lecture_i2ml`
- The tool automatically identifies the correct topic assuming both topics and `.tex` file names are unique across all lectures.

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

Or for an entire topic, including the copy of PDFs to `slides-pdf` and a cleanup of intermediate files beforehand:

```sh
lecheck compile -t cart --docker --pdf-copy --preclean
```


- Compile a a file without the speaker margin

```sh
lecheck compile -s slides-regu-early-stopping --no-margin
```
