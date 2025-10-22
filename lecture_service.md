> [!IMPORTANT]  
> Setting up the service repo locally is mostly **optional**.
> If your goal is only to work on and compile slides or exercises, the the service repo can help you by installing the necessary LaTeX packages.
> You need to set up the service repo locally if you plan on doing work *across multiple lectures at once*, or if you want to perform "DevOpsy" tasks. 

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

## Slide Compilation Checks

Each lecture has two workflows to

1) check all slides compile on the default branch, which is rendered as a website and linked from the README
2) check a PR that touches slides and related files has slides rendering correctly, which is added as a table commented to the PR automatically.

For I2ML, the README looks like this and as the GitHub Actions status badge indicating failing compilations:

![image](https://github.com/user-attachments/assets/49e71fe7-0f58-4f26-b98f-19242e55d750)

The badge right next to it takes you to the slide check overview where you can see the status of each slide, and for the failing slide you usually find the salient errr message extracted from the log:

![image](https://github.com/user-attachments/assets/2429d512-88a3-4580-960a-5fd02c23aea4)


## LaTeX Service / Macro / Style files

The repo contains a bunch a bunch of service files, to set up the slides and enable some macros documented here in the wiki.
You likely don't need to bother with this at at all, but this docs at least the file layout and their respective purposes.
All of these files are in subfolder "style" and will be copied over into the child lecture repo, when a service PR is generated. 
So don't change them locally.

* preamble_slides.tex, preamble_exercises.tex, preamble_cheatsheets.tex: Latex preamble files, included in the respective 3 latex file groups, setting up latex packages, etc.

* frame2.sty, framei.sty, image.sty, splitV.sty, customitemize.sty: These are all files defining the latex helper macros.

* beamerposter.sty: For the cheatsheets

* beamerthememlr.sty:For the cheatsheets

* lmu-lecture.sty: beamer setup for the slides, including layout, colors, speaker margin, ...

## Additional Functionality 

The service repo has grown additional functionality apart from slide-related things.

### Counting Files

A separate RMarkdown file can be rendered to count all files per directories in lecture folders.
If you have not set up this repository already, run:

```sh
make install-service
```

And then render the report:

```
rmarkdown::render("file_counts.Rmd")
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
