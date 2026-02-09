Tools to audit the **script > figure > slide** dependency chain within a lecture chapter. This helps keep lectures clean and reproducible by answering:

- Which figures in `figure/` or `figure_man/` are not used by any slide?
- Which figures are referenced by slides but don't exist on disk?
- Do all R scripts in `rsrc/` still run successfully?
- Which scripts produce figures that no slide actually uses?
- Which R packages are needed but not installed?

## Prerequisites

Install the `lese` package from the [lecture_service](https://github.com/slds-lmu/lecture_service) repository. 

Directly from GitHub:

```r
pak::pak("slds-lmu/lecture_service")
```

Or from within `lecture_service/` if you have it locally:

```r
pak::local_install()
```

## Quick Start

### Single chapter 

The most common workflow is auditing the chapter you're working on. From the **chapter directory** (e.g. `lecture_i2ml/slides/evaluation/`):

```sh
# Compile slides first (recommended -- enables robust .fls-based figure detection)
make slides

# Audit: identify orphaned/missing figures, check script dependencies
make audit

# Full audit including script execution
make audit run=true
```

### Running scripts from rsrc/

From the **rsrc directory** (e.g. `lecture_i2ml/slides/evaluation/rsrc/`):

```sh
# Check and install missing R package dependencies
make deps

# Run all R scripts in isolated subprocesses
make

# Increase timeout for long-running scripts (default: 300s)
make all timeout=600
```

Each script runs in its own `callr` subprocess with the working directory set to `rsrc/`, so scripts are isolated from each other and failures are reported immediately without stopping the rest.

### All chapters (HTML report)

From the **lecture root directory** (e.g. `lecture_i2ml/`):

```sh
# Static audit (no script execution)
make audit

# Full audit including script execution
make audit run=true
```

This renders an HTML report `chapter_audit.html` into the lecture directory with:

- An **overview table** summarizing all chapters (script/figure counts, orphaned/missing figures, missing packages)
- A consolidated **missing packages** section with a single install command
- **Per-chapter details** with figure usage tables, missing figures, and (if `run=true`) script execution results

## Figure Detection Methods

The audit needs to determine which figures each slide references. There are two methods:

| Method    | How it works                                                          | Pros                                               | Cons                                         |
| --------- | --------------------------------------------------------------------- | -------------------------------------------------- | -------------------------------------------- |
| **regex** | Parses `.tex` source for `\includegraphics`, `\image*`, `\imageFixed` | Fast, no compilation needed                        | Misses dynamic paths (e.g. `\foreach` loops) |
| **fls**   | Reads `.fls` recorder files produced by `latexmk`                     | Captures every file the TeX engine actually opened | Requires prior `make slides`                 |

The default is `method=auto`: if `.fls` files exist for all slides in a chapter, use them; otherwise fall back to regex. You can force a method explicitly:

```sh
make audit method=fls     # error if .fls files missing
make audit method=regex   # always use regex
```

**Recommendation:** Run `make slides` before `make audit` for best results:

```sh
make slides    # compiles slides, generates .fls files
make audit     # auto-detects .fls, uses them for robust detection
```

## Identifying Unused Figures

**Goal:** Find figures in `figure/` or `figure_man/` that are not referenced by any slide `.tex` file.

No scripts need to run -- this is a static cross-reference check between files on disk and slide references. Both `figure/` (script-generated) and `figure_man/` (manually created) directories are audited.

From the **chapter directory**:

```sh
make audit
```

From the **lecture root** (all chapters):

```sh
make audit
```

In the generated HTML, orphaned figures show up as rows with a red cross in the "Used by slide" column. The `figure/` and `figure_man/` directories are shown in separate tables.

### What to do with orphaned figures

- If the figure is truly unused, delete it and its generating script (if any):
  ```sh
  git rm slides/<chapter>/figure/<unused-figure>.png
  git rm slides/<chapter>/figure_man/<unused-figure>.png
  ```
- If the figure _should_ be used, add it to the appropriate slide

## Identifying Unused Scripts

**Goal:** Find scripts in `rsrc/` that produce no figure used by any slide.

This requires running the scripts (`run=true`), because the audit needs to know which figures each script produces. It works by snapshotting `figure/` before and after each script runs, detecting new or modified files.

From the **chapter directory**:

```sh
make audit run=true
```

From the **lecture root** (all chapters):

```sh
make audit run=true
```

The report shows orphaned scripts in a dedicated table per chapter.

### What to do with orphaned scripts

- Verify the script is truly not needed. It may produce intermediate data rather than figures, in which case it's expected to appear as "orphaned"
- If the script _is_ genuinely unused, remove it:
  ```sh
  git rm slides/<chapter>/rsrc/<unused-script>.R
  ```

## Running Scripts to Check Reproducibility

**Goal:** Run all R scripts to verify they still execute without errors and produce the expected figures.

Each script is executed in an isolated R subprocess (via `callr`) with the working directory set to `rsrc/`. Scripts must be self-contained.

### Running from rsrc/

The simplest way to run all scripts for a chapter:

```sh
cd slides/<chapter>/rsrc/
make
```

This runs every `.R` script in the directory and reports success/failure, elapsed time, and produced figures for each.

To increase the timeout for long-running simulations:

```sh
make all timeout=600
```

### Running via audit

To run scripts as part of the full audit (which also identifies orphaned scripts and figures):

```sh
# From chapter directory
make audit run=true

# From lecture root (all chapters)
make audit run=true
```

The HTML report shows a per-chapter table with status, execution time, produced figures, and error messages for failed scripts.

### Handling Missing Packages

Before running scripts, check and install missing dependencies. From the **rsrc directory**:

```sh
make deps
```

This statically analyzes all scripts for `library()`, `require()`, and `pkg::fn` calls, reports which packages are missing, and offers to install them.

The audit also detects missing packages automatically. The HTML report consolidates these across all chapters with a single install command.

### Handling Script Failures

Common reasons for script failures:

1. **Missing packages** -- install them with `make deps` in rsrc/, then re-run
2. **Missing data files** -- some scripts depend on data that must be generated first. Check if there's a specific execution order
3. **Timeout** -- the default is 300 seconds (5 minutes). Increase with `timeout=600`
4. **Path assumptions** -- scripts should assume the working directory is `rsrc/`. Paths like `../figure/` are expected to work. See the [Slide Code Guide](Slide-Code-Guide) for conventions

## Makefile Targets Summary

### Chapter directory (`slides/<chapter>/`)

| Target                  | Description                                              |
| ----------------------- | -------------------------------------------------------- |
| `make audit`            | Static audit: orphaned/missing figures, missing packages |
| `make audit run=true`   | Full audit including script execution                    |
| `make audit method=fls` | Force .fls-based figure detection                        |

### Script directory (`slides/<chapter>/rsrc/`)

| Target                 | Description                                      |
| ---------------------- | ------------------------------------------------ |
| `make` or `make all`   | Run all .R scripts in isolated subprocesses      |
| `make all timeout=600` | Run all scripts with custom timeout              |
| `make deps`            | Check and install missing R package dependencies |

### Lecture root (`lecture_<name>/`)

| Target                  | Description                                        |
| ----------------------- | -------------------------------------------------- |
| `make audit`            | Render HTML audit report for all chapters          |
| `make audit run=true`   | Full audit with script execution for all chapters  |
| `make audit method=fls` | Force .fls-based figure detection for all chapters |

## R Functions (for interactive use)

The Makefile targets wrap functions from the `lese` R package. These can be useful for interactive exploration or scripting:

| Function                 | Purpose                                                   |
| ------------------------ | --------------------------------------------------------- |
| `audit_chapter()`        | Audit a single chapter (returns a list with results)      |
| `render_chapter_audit()` | Render HTML audit report for all chapters                 |
| `run_chapter_scripts()`  | Run all scripts in a chapter, track produced figures      |
| `run_script()`           | Run a single R script in an isolated subprocess           |
| `check_script_deps()`    | Check/install missing package dependencies for a chapter  |
| `extract_script_deps()`  | Extract package names from script files (static analysis) |
| `parse_slide_figures()`  | Extract figure references from a `.tex` file              |

All functions accept a `lecture_dir` parameter defaulting to the current directory. When working from within a lecture repo (e.g. `lecture_i2ml/`), the defaults work without configuration.
