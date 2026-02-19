> [!WARNING]
> This functionality is under active development on the [`figure-repro`](https://github.com/slds-lmu/lecture_service/tree/figure-repro) branch and not yet rolled out to lectures. Makefile targets and R functions described here may change before the final release.

Tools to audit the **script > figure > slide** dependency chain within a lecture chapter. This helps keep lectures clean and reproducible by answering:

- Which figures in `figure/` or `figure_man/` are not used by any slide?
- Which figures are referenced by slides but don't exist on disk?
- Which R packages are needed but not installed?

## Prerequisites

Install the `lese` package from the [lecture_service](https://github.com/slds-lmu/lecture_service) repository.

Directly from GitHub:

```r
pak::pak("slds-lmu/lecture_service")
```

Or via Make from the **lecture root** (e.g. `lecture_i2ml/`):

```sh
make install-lese
```

## Quick Start

### Single chapter

From the **chapter directory** (e.g. `lecture_i2ml/slides/evaluation/`):

```sh
# Compile slides first (recommended -- enables robust .fls-based figure detection)
make slides

# Audit: identify orphaned/missing figures, check script dependencies
make audit
```

### All chapters (HTML report)

From the **lecture root** (e.g. `lecture_i2ml/`):

```sh
make audit
```

This renders `chapter_audit.html` with an overview table, consolidated missing packages, and per-chapter details.

### Managing script dependencies

From the **rsrc directory** (e.g. `lecture_i2ml/slides/evaluation/rsrc/`):

```sh
make deps                 # check which R packages are missing
make install-deps         # install missing packages via pak
```

### Running scripts

From the **rsrc directory**:

```sh
make                      # run all .R scripts in isolated subprocesses
make all timeout=600      # increase timeout for long-running scripts (default: 300s)
```

Each script runs in its own `callr` subprocess with the working directory set to `rsrc/`, so scripts are isolated from each other and failures don't stop the rest.

### End-to-end reproducibility check

From the **chapter directory**:

```sh
make check-repro
```

This runs a full reproducibility validation:

1. **Deletes** all generated figures in `figure/` (preserves `attic/`)
2. **Runs** all `rsrc/` scripts to regenerate figures
3. **Compiles** slides to verify everything still works

Use this to verify that `rsrc/` scripts alone can reproduce all figures needed for slide compilation, without relying on checked-in figures.

### Cleaning up orphaned figures

From the **chapter directory**:

```sh
make clean-orphaned-figures
```

Deletes figures in `figure/` and `figure_man/` that are not referenced by any slide. Figures in `attic/` are never deleted. Since figures are git-tracked, this is easily reversible with `git checkout`.

## Figure Detection Methods

The audit needs to determine which figures each slide references. There are two methods:

| Method    | How it works                                                          | Pros                                               | Cons                                         |
| --------- | --------------------------------------------------------------------- | -------------------------------------------------- | -------------------------------------------- |
| **regex** | Parses `.tex` source for `\includegraphics`, `\image*`, `\imageFixed` | Fast, no compilation needed                        | Misses dynamic paths (e.g. `\foreach` loops) |
| **fls**   | Reads `.fls` recorder files produced by `latexmk`                     | Captures every file the TeX engine actually opened | Requires prior `make slides`                 |

The default is `method=auto`: if `.fls` files exist for all slides in a chapter, use them; otherwise fall back to regex. You can force a method:

```sh
make audit method=fls     # error if .fls files missing
make audit method=regex   # always use regex
```

**Recommendation:** Run `make slides` before `make audit` for best results. The `.fls` method is more accurate because it reflects what LaTeX actually reads during compilation.

### Why a figure may appear orphaned even though it's in a .tex file

With `.fls`-based detection (the default after `make slides`), the audit reports what LaTeX **actually read** during compilation. A figure can appear orphaned despite being referenced in the `.tex` source if:

- **Commented out:** The `\includegraphics` line is preceded by `%`, e.g. `%\includegraphics{figure/foo.png}`. This is correct — commented-out references are intentionally unused.
- **Inside a disabled conditional:** The reference is inside `\iffalse...\fi`, `\if0...\fi`, or a similar TeX conditional that prevents evaluation. The figure path exists in the source but LaTeX never processes it.
- **Stale `.fls` files:** The `.fls` file was generated from an older version of the `.tex` source. Re-run `make slides` to regenerate fresh `.fls` files.

The **regex** method (`method=regex`) would detect all of these since it only looks at raw text, but it cannot distinguish active from inactive code.

If you see an unexpected orphan, check the `.tex` source for comments or conditionals around the reference.

## Understanding Audit Results

### Orphaned figures

Figures in `figure/` or `figure_man/` not referenced by any slide. Both directories are audited separately. Figures in `attic/` subdirectories are listed separately as informational — they are intentionally "parked" and not flagged as problems.

What to do:
- Bulk-delete orphaned figures: `make clean-orphaned-figures`
- Or delete individually:
  ```sh
  git rm slides/<chapter>/figure/<unused-figure>.png
  ```
- If the figure _should_ be used, add it to the appropriate slide

### Missing figures

Figures referenced by a slide but not present on disk. Usually means a script hasn't been run yet, or the figure was accidentally deleted.

What to do:
- Run the scripts from rsrc/: `cd rsrc && make`
- If the reference is stale, remove it from the slide

### Missing packages

R packages required by scripts but not installed. Detected statically by scanning for `library()`, `require()`, and `pkg::fn` calls.

What to do:

- From the rsrc directory: `make install-deps`
- The HTML report consolidates missing packages across all chapters with a single install command

Note that indirect dependencies are not detected automatically (e.g. `farff` can be required by `OpenML` but is not automatically installed with `OpenML`)

### Script failures

Common reasons for script failures:

1. **Missing packages** — install with `make install-deps` in rsrc/
2. **Missing data files** — some scripts depend on data generated by other scripts; check execution order
3. **Timeout** — default is 300s (5 min), increase with `make all timeout=600`
4. **Path assumptions** — scripts should assume the working directory is `rsrc/`. Paths like `../figure/` are expected to work. See the [Slide Code Guide](Slide-Code-Guide) for conventions

## Makefile Targets Reference

### Chapter directory (`slides/<chapter>/`)

| Target                       | Description                                                                   |
| ---------------------------- | ----------------------------------------------------------------------------- |
| `make slides`                | Compile slides (generates .fls files for audit)                               |
| `make audit`                 | Audit: orphaned/missing figures, missing packages                             |
| `make audit method=fls`      | Force .fls-based figure detection                                             |
| `make audit method=regex`    | Force regex-based figure detection                                            |
| `make clean-orphaned-figures`| Delete orphaned figures in `figure/` and `figure_man/` (preserves `attic/`)   |
| `make check-repro`           | End-to-end: delete `figure/`, run scripts, compile slides                     |

### Script directory (`slides/<chapter>/rsrc/`)

| Target                 | Description                                 |
| ---------------------- | ------------------------------------------- |
| `make` or `make all`   | Run all .R scripts in isolated subprocesses |
| `make all timeout=600` | Run scripts with custom timeout             |
| `make deps`            | Check which R packages are missing          |
| `make install-deps`    | Install missing R packages via pak          |

### Lecture root (`lecture_<name>/`)

| Target                       | Description                                        |
| ---------------------------- | -------------------------------------------------- |
| `make audit`                 | Render HTML audit report for all chapters           |
| `make audit method=fls`      | Force .fls-based figure detection for all chapters  |
| `make audit method=regex`    | Force regex-based figure detection                  |

## R Functions (for interactive use)

The Makefile targets wrap functions from the `lese` R package:

| Function                    | Purpose                                                   |
| --------------------------- | --------------------------------------------------------- |
| `audit_chapter()`           | Audit a single chapter (returns a list with results)      |
| `render_chapter_audit()`    | Render HTML audit report for all chapters                 |
| `clean_orphaned_figures()`  | Delete orphaned figures (dry run by default)               |
| `run_chapter_scripts()`     | Run all scripts in a chapter, track produced figures      |
| `run_script()`              | Run a single R script in an isolated subprocess           |
| `check_script_deps()`       | Check/install missing package dependencies for a chapter  |
| `extract_script_deps()`     | Extract package names from script files (static analysis) |
| `parse_slide_figures()`     | Extract figure references from a `.tex` file              |

All functions accept a `lecture_dir` parameter defaulting to the current directory. When working from within a lecture repo (e.g. `lecture_i2ml/`), the defaults work without configuration.
